# wallet_tg_miner — a "vanity" address generator for Telegram Wallet (WalletTg), in C++

[Русский](README.md) · **English**

A portable offline tool that searches for a Telegram wallet address (`WalletTg`,
an address of the form `UQ...`) with a chosen ending or prefix. It runs entirely
on your own computer, with no network access and no third-party farm. A ready
Android app is included as well (see section 11).

> ⚠️ This tool is for the owner of the key. Verify the generated phrase
> (mnemonic) on-chain **before** putting any funds on the address.
> Details are in the "Warnings" section.

---

## 1. What is inside

| File               | Purpose                                                           |
|--------------------|-------------------------------------------------------------------|
| `wallet_tg_miner.cpp`    | All the logic: SHA-256/512, HMAC-SHA512, PBKDF2, BIP39, SLIP-0010, ed25519, TON cell hashing, base64url, CRC16, the multi-threaded search |
| `ed25519_fast.h`   | Fast fixed-base ed25519 public-key derivation for the mining hot loop (see 7.1) |
| `bip39_english.h`  | The English BIP39 wordlist (2048 words), generated automatically   |
| `monocypher.c`     | Vendored crypto (CC0 / BSD-2-Clause) — the curve group operations used by ed25519 |
| `monocypher.h`     | Monocypher header                                                  |
| `ocl.h`            | Minimal OpenCL declarations (loaded at runtime from `OpenCL.dll` / `libOpenCL.so`, no SDK needed) |
| `gpu_opencl.cpp`   | OpenCL host side: device discovery, program build, batched kernel launches, pipelining |
| `gpu_opencl.h`     | GPU engine interface (`gpu::probe`, `gpu::AppDeriver`)             |
| `gpu_kernels.h`    | The OpenCL kernel source (PBKDF2 + SLIP-0010), compiled into the binary |
| `Makefile`, `CMakeLists.txt`, `build.bat`, `build.sh` | Build scripts                      |
| `test-linux.sh`    | Build + self-test + benchmark in one command (Linux)               |
| `docs/`            | Step-by-step install guides for beginners (Windows / Ubuntu, RU and EN) |
| `android/`         | Android app project (Gradle + JNI): builds an APK on the same core |

There are no external dependencies: no OpenSSL, no libsodium, no Boost.
The GPU path is **optional**: without OpenCL the program silently runs on the CPU.

---

## 2. Building

Any C++17 compiler will do.

> **You can skip building entirely.** Every tag in [Releases](../../releases) is
> published with ready-made builds: `wallet-tg-windows-x86_64.zip` (containing
> `wallet_tg_miner.exe` and `start.bat`), `wallet-tg-linux-x86_64.tar.gz` and
> `wallet-tg-linux-aarch64.tar.gz` (containing a ready-to-run `wallet-tg`), plus
> the bare Linux binaries `wallet_tg_miner_linux_x86_64` /
> `wallet_tg_miner_linux_aarch64`. The Linux builds are static, so they run on any
> distribution (glibc and musl, Alpine included) with nothing to install; the
> Windows build uses `/MT`, so it needs no VC++ redistributable.
> Each binary is run through `--selftest` in CI before it is published.
> Limitation: static builds **cannot use the GPU** — `dlopen` needs a shared glibc;
> for `--gpu` build dynamically (see the variants below).
>
> **Step-by-step guides for beginners** (no building):
> [Windows](docs/install-windows.en.md) · [Ubuntu](docs/install-ubuntu.en.md) ·
> по-русски: [Windows](docs/install-windows.md) · [Ubuntu](docs/install-ubuntu.md)

### Variant A. Zig (most portable, no toolchain to install)

```bash
zig cc -O3 -c monocypher.c -o monocypher.o
zig c++ -std=c++17 -O3 -c gpu_opencl.cpp -o gpu_opencl.o
zig c++ -std=c++17 -O3 -c wallet_tg_miner.cpp -o wallet_tg_miner.o
zig c++ -O3 wallet_tg_miner.o gpu_opencl.o monocypher.o -o wallet_tg_miner.exe -ladvapi32      # Windows
zig c++ -O3 wallet_tg_miner.o gpu_opencl.o monocypher.o -o wallet_tg_miner -pthread -ldl      # Linux
```

### Variant B. GCC / Clang (Linux, macOS, MinGW)

```bash
g++ -std=c++17 -O3 -pthread wallet_tg_miner.cpp gpu_opencl.cpp monocypher.c -o wallet_tg_miner -ldl
```

On Linux the `-ldl` flag is for `dlopen` (not required on glibc ≥ 2.34); on macOS it
is not needed at all. On Windows with MinGW add `-ladvapi32`.

### Variant C. MSVC (Visual Studio)

```bat
cl /nologo /std:c++17 /O2 /EHsc wallet_tg_miner.cpp gpu_opencl.cpp monocypher.c /Fe:wallet_tg_miner.exe advapi32.lib
```

> MSVC has no `unsigned __int128`, so this build keeps the reference (slower)
> ed25519 for the CPU tail. Everything else, including `--gpu`, works the same.

### Variant D. Make / CMake

```bash
make            # or: cmake -B build && cmake --build build --config Release
```

One-liners are in `build.bat` (Windows) and `build.sh` (Linux/macOS).

### Variant E. Verify the build on Linux (`test-linux.sh`)

```bash
sh test-linux.sh            # build + self-test + benchmark
sh test-linux.sh --search   # the same plus one real address search

CXX=clang++ sh test-linux.sh   # with another C++17 compiler
```

The script downloads nothing and writes nothing outside the source directory.
Exit code `0` means the build succeeded, every reference vector matched and (with
`--search`) an address was actually found. Tested on Ubuntu 22.04 / 24.04,
Debian 12, g++ 11–13, clang 18 and on aarch64.

> **About `build.sh` and line endings.** Run it as `sh build.sh` (the file is
> executable, but `./build.sh` does not work everywhere — for example on a
> `noexec` mount). If the tree was checked out on Windows with
> `core.autocrlf=true` and moved to Linux, CRLF line endings break `build.sh`
> (`set: Illegal option -`); `.gitattributes` pins `*.sh` to LF.

---

## 3. Quick start

**The easiest way (Windows):** download `wallet-tg-windows-x86_64.zip` from
[Releases](../../releases/latest), unpack it and double-click
`wallet_tg_miner.exe` — a wizard opens with a menu: **(1)** find a vanity address,
**(2)** check a phrase from an old version, **(3)** show a demo phrase of the old
defect (developer mode) — just like in the Android app. Alternatively run
`start.bat` (a menu). The window does not close by itself. Step-by-step for
beginners: [Windows](docs/install-windows.en.md).

**The easiest way (Linux):** one command, nothing to compile —
[docs/install-ubuntu.en.md](docs/install-ubuntu.en.md). Afterwards the wizard is
started with `wallet-tg`.

> **If the address is going to be imported into Telegram, use phrase mode.**
> In the wizard that is item **1** (also the default). Then, after importing the
> words, Telegram will show **exactly that address**. The `subwallet` mode is much
> faster but produces an address that a stock client does **not** reproduce.

> **Russian text in the console.** On Windows the window switches itself to UTF-8
> for the duration of the run (otherwise the text would be mojibake) and restores
> the previous code page on exit. If you do not want that (your own terminal with
> a configured encoding) — set the environment variable `WTM_NO_UTF8_CONSOLE=1`.

From the command line:

```bash
# 1) Check that the cryptography matches the reference (do this once)
wallet_tg_miner --selftest

# 2) Mnemonic search: the words control the address (app scheme, default)
wallet_tg_miner --mode phrase --suffix TG

# 3) subwalletId search: much faster, but the address depends on subwalletId
wallet_tg_miner --mode subwallet --suffix TG
```

Example output (`phrase` mode):

```
=== FOUND ===
  address     : UQDWFxZ_pAUoLlmiIpK8akWkp_KJvnNuK28G-0C1dHYXTpTG
  raw         : 0:d617167fa405282e59a22292bc6a45a4a7f289be736e2b6f06fb40b57476174e
  subwalletId : 0x7FFF7F11 (2147450641)
  public key  : 45ce63444e9db45251797dc26ebb1937f61f5034a66a6eeb0ac346432c60cc76
  mnemonic    : asset fence tourist setup surprise anchor across cluster young manual couple utility
  attempts    : 3081
  elapsed     : 4.9s

--- IMPORT CHECK (will the wallet show this address?) ---
  RESULT   : YES - import this phrase into Telegram Wallet (@wallet) and it
             will show THIS address:
               * standard subwalletId 0x7FFF7F11
               * app derivation (PBKDF2 + SLIP-0010 m/44'/607'/0')
  Reminder : verify on-chain (address -> public key) before funding.
```

---

## 4. Command-line options

| Option | Meaning |
|-------|----------|
| `--suffix STR`  | the address must end with `STR` (default) |
| `--prefix STR`  | `STR` right after the `UQ`/`EQ` tag (position 2) |
| `--at N`        | match `STR` at base64 character number `N` (0..47) |
| `--ci`          | case-insensitive matching |
| `--mode phrase` | vary the mnemonic (default). The address is reproduced from the words when imported into Telegram |
| `--mode subwallet` | vary only `subwalletId` (~3000× faster). The address is reproducible only with the same `subwalletId` |
| `--scheme app`  | `app` scheme (default): BIP39-PBKDF2 + SLIP-0010 `m/44'/607'/0'`; matches the Telegram import |
| `--scheme ton`  | native TON scheme (`@ton/crypto`); the phrase imports into regular TON wallets |
| `--words 12\|24` | mnemonic length (default 12) |
| `--threads N`   | worker threads (default: all cores) |
| `--mnemonic "..."` | fix the mnemonic (for `subwallet` mode) |
| `--subwallet HEX`  | fix `subwalletId` (default `0x7FFF7F11`) |
| `--testnet`     | test network (`subwalletId = 0x7FFF7FFD`, tag `0xD1`) |
| `--max-tries N` | stop after `N` attempts |
| `--quiet`       | do not print progress |
| `--bench`       | measure hashing throughput and exit |
| `--selftest`    | run the built-in test vectors and exit |
| `--gpu`         | run PBKDF2 + SLIP-0010 on the GPU (`phrase` mode, `app` scheme, 12 words). Without OpenCL it falls back to the CPU |
| `--no-gpu`      | disable the GPU (the GPU is only enabled by an explicit `--gpu`) |
| `--gpu-info`    | print the detected OpenCL device and exit |
| `--gpu-test`    | compare GPU and CPU derivation, then exit |
| `--gpu-bench`   | measure the GPU pipeline: synchronous vs pipelined, depths 1..3 |
| `--gpu-batch N` | candidates per batch (default 65536) |
| `--gpu-depth N` | batches kept in flight (default 3; 1 disables overlap) |
| `--gpu-sync`    | same as `--gpu-depth 1` |
| `--wizard`      | interactive wizard: search / old-version phrase check / demo (starts automatically on double-click) |

The default `subwalletId` values come from the official Telegram Wallet contract —
[`contracts/WalletTg/storage.tolk`](https://github.com/ton-blockchain/tg-wallet-contract/blob/10a0d2b9e87bd0a5e9135c2431e3eb15c6a0485c/contracts/WalletTg/storage.tolk)
(the comment on the `subwalletId` field):

| Network | Default `subwalletId` |
|---------|-----------------------|
| mainnet | `0x7FFF7F11` |
| testnet | `0x7FFF7FFD` |

> ⚠️ **The default testnet `subwalletId` was fixed.** It used to be `0x7FFF7F7D`
> (a typo for `0x7FFF7FFD`), so addresses generated with `--testnet` before that fix
> were **wrong**. The mainnet value (`0x7FFF7F11`) never changed.

Pattern characters are the base64url alphabet: `A-Z a-z 0-9 - _`.

> **Not every address position is free.** The address is 36 bytes: tag (1),
> workchain (1), hash (32), CRC16 (2). The tag and the workchain are fixed, so the
> first two characters are always `UQ` (or `0Q` on testnet), and **the third
> character can only be `A`, `B`, `C` or `D`** — it carries just two free hash
> bits. An `--prefix` must therefore start with `A-D`: `--prefix user` can never
> match, while `--prefix dark` or `--prefix user --at 3` will. Since 1.4.0 the tool
> checks this up front and exits with a hint instead of searching forever.

Examples:

```bash
wallet_tg_miner --mode subwallet --suffix wo1f --threads 8
wallet_tg_miner --mode phrase --suffix TG --words 24
wallet_tg_miner --mode phrase --scheme ton --suffix TG --words 24
wallet_tg_miner --mode subwallet --prefix AB --ci
wallet_tg_miner --mode subwallet --suffix TG --mnemonic "duty radar crop circle search fantasy crane live question gravity confirm corn"
```

---

## 5. How it works

### 5.1. The address formula

A wallet address is the hash of `StateInit`, where:

* `code` — the immutable `WalletTrampoline` contract (24 bytes, hash
  `9149ae51…768`);
* `data` — the storage: `0x00 | seqno:uint32 | subwalletId:uint32 | publicKey:256`.

```
hash     = SHA256( StateInit{ code, data } )
friendly = base64url( tag:u8 | workchain:i8 | hash:256 | crc16:u16 )
```

On mainnet non-bounceable addresses start with `UQ`. The cell hashing algorithm
(descriptors, padding, depths and reference hashes) is replicated byte for byte
against the `@ton/core` reference — see `--selftest`.

### 5.2. Two search modes and two derivation schemes

**`phrase` mode** — the mnemonic itself varies. Two schemes are supported
(`--scheme`):

* `app` (default) — BIP39 derivation (function `FU`):

  ```
  mnemonic -> PBKDF2-HMAC-SHA512(password=phrase, salt="mnemonic", 2048) -> seed
           -> SLIP-0010 ed25519, path m/44'/607'/0'                     -> secret
           -> ed25519 public key                                        -> pubkey
  ```

  The mnemonic here is a regular **valid BIP39** phrase (12 words with a checksum).

* `ton` — the native TON scheme, exactly like `mnemonicToPrivateKey` in
  `@ton/crypto`:

  ```
  entropy = HMAC-SHA512(key = phrase, msg = "")
  seed    = PBKDF2-HMAC-SHA512(password = entropy, salt = "TON default seed", 100000)
  secret  = seed[0..31]        pubkey = ed25519(secret)
  ```

  The phrase here is a "valid TON mnemonic": any dictionary words that pass
  `PBKDF2(entropy, "TON seed version", 390)[0] == 0` (probability 1/256). Such
  phrases import into regular TON wallets unchanged.

In `phrase` mode `subwalletId` is fixed (`0x7FFF7F11`).

**`subwallet` mode** — the key is fixed and `subwalletId` is varied (a 32-bit
space). One attempt needs only `SHA-256` + `CRC16` + `base64`, which makes it
thousands of times faster. But such an address is reproducible from the mnemonic
**only** by a client that uses the same `subwalletId`.

> **Important.** For a self-made miner **12 words** are enough: both the address and
> the private key are derived from `FU(phrase)`, which is self-consistent and
> immediately spendable. Some services use a trickier scheme and hand out
> **24 words = anchor(12) + signing(12)**, where the address comes from `anchor`
> (words 1–12) and the working key from `signing` (words 13–24), after which the
> contract key is replaced by a `ChangePublicKey` transaction. That is needed
> because the service mines the phrase server-side and must not learn your final
> key. See section 9.

### 5.3. Difficulty

The expected number of attempts is ≈ `64^N`, where `N` is the pattern length:

| Length | Expected attempts | `phrase` app (≈0.5k/s) | `phrase` ton (≈3/s) | `subwallet` (≈1.4M/s) |
|------:|------------------:|-----------------------:|--------------------:|----------------------:|
| 2 | 4.1·10³   | instant  | ~20 min | instant |
| 3 | 2.6·10⁵   | ~9 min   | ~24 h   | instant |
| 4 | 1.7·10⁷   | ~9 h     | ~2 months | ~12 s |
| 5 | 1.1·10⁹   | ~24 days | —       | ~13 min |
| 6 | 6.9·10¹⁰  | —        | —       | ~14 h |

(The speeds are for a 4-core AMD A8-6600K; a modern CPU is several times faster.
The `ton` scheme in `phrase` mode is much slower because of the 100 000-iteration
PBKDF2 and the mandatory "valid TON mnemonic" check. With `--gpu` the `phrase`/`app`
row gets roughly another 30× — see 7.1.)

---

## 6. Correctness checks

`--selftest` compares the implementation against independent references:

* `SHA256("abc")`, `SHA512("abc")`, `HMAC-SHA512`, `PBKDF2-HMAC-SHA512`;
* the trampoline contract hash `9149ae51…768`;
* the `pubkey → address` reference vector (cross-checked with `@ton/core`
  `contractAddress`): `pubkey 000102…1e1f` →
  `UQAbzItZqG4Emy2gouoSMn5PXT--1pT6KuO_JlzeTOKAh_E7`;
* the derivation of the mnemonic `abandon … about` → `secret b477ef5e…` →
  `pubkey 7952e941…` → `UQD4d2pz…`;
* BIP39 generation for 12 and 24 words (reference phrases from zero entropy);
* the native TON scheme: `mnemonicNew`/`mnemonicToPrivateKey` from `@ton/crypto`
  → `pubkey 752e39c1…` → `UQDWukXC…` (and the `isBasicSeed` check);
* the fast fixed-base ed25519 against the reference implementation on 256
  deterministic seeds plus the control vector;
* the old deterministic stream (see section 12): phrase #0
  `knife term question marble … exclude` → `UQB2dHHy…dUy9`, a hit at `#6706`,
  a miss, and a phrase with a bad checksum.

All of it matches the `@ton/core` / `@ton/crypto` / `tweetnacl` references.
Addresses found by the tool were additionally cross-checked against `@ton/core`
(`contractAddress`) byte for byte.

---

## 7. Performance (`--bench`)

```
sha256          :      2022705/s
sha512          :      1536328/s
ed25519 pubkey  :         7061/s
ed25519 pubkey  :        21300/s   (fast fixed-base, used by --gpu)
phrase attempt  :          178/s   (per core)
subwallet try   :       449121/s   (per core)
gpu pbkdf2+slip :         5432/s   (gfx803)
```

The second `ed25519 pubkey` line is the fast fixed-base implementation (5 × 51-bit
limbs plus a table of precomputed points): about 3× faster than Monocypher, used
**only** in the `--gpu` hot loop, where the CPU is left with turning the GPU's
batch of secrets into keys. Every check, `--selftest` and the phrase shown to the
user still go through the reference implementation. On compilers without
`unsigned __int128` (MSVC) the line is absent — everything runs on Monocypher,
just slower.

`phrase` mode is bound by PBKDF2 (2048 iterations) — that is expected and matches
the ≈`64^N` estimate. For long patterns use `--mode subwallet` or the GPU.

### 7.1. GPU acceleration (OpenCL)

`--gpu` moves the most expensive part of the derivation — `PBKDF2-HMAC-SHA512`
(2048 iterations) and `SLIP-0010` (`m/44'/607'/0'`) — onto the graphics card.
The ed25519 public key and the TON address hash stay on the CPU: they are cheap
steps, and several threads compute them in parallel.

* **No SDK needed.** The OpenCL runtime (`OpenCL.dll` on Windows, `libOpenCL.so` on
  Linux, `OpenCL.framework` on macOS) is loaded dynamically at run time. No headers,
  no `.lib` at build time.
* **Automatic fallback.** Without OpenCL or a driver, `--gpu` quietly returns to the
  CPU — the program does not fail because of a missing GPU.
* **Stages are overlapped.** Up to three batches are kept in flight: while the CPU
  computes keys for one, the GPU is already working on the next ones. Each batch has
  its own command queue, so waiting for a result does not hold up the others.
  Previously the batches ran strictly one after another, which cost up to a third of
  the speed on a machine with a fast card and a slow CPU.
* **Correctness.** The kernel replicates the CPU derivation byte for byte;
  `--gpu-test` compares GPU and CPU on a set of mnemonics and prints `[ok]`. Worth
  running once after a driver update.
* **Only `phrase` + `app` + 12 words.** Other combinations (24 words, `ton` scheme,
  `subwallet` mode) use the regular CPU path.
* **A dynamic build is required.** A static binary (`-static`, and both prebuilt
  files in Releases) cannot see the GPU: `dlopen` does not work in a static glibc.
  For `--gpu` build as in variants B–D.

```bash
wallet_tg_miner --gpu-info              # show the detected card
wallet_tg_miner --gpu-test              # compare GPU with CPU
wallet_tg_miner --gpu-bench             # measure the pipeline: depths 1..3
wallet_tg_miner --gpu --suffix TG       # search with acceleration
```

`--gpu-bench` prints the speed of the synchronous mode and of every pipeline depth,
plus the per-stage split (mnemonic generation, GPU, CPU tail), and suggests the best
depth:

```
synchronous   :       5098 mnemonics/s   (derive() then tail)
  gpu stage   :     5.99 s   (93 % of wall)
  cpu tail    :     0.38 s   (6 % of wall)

pipelined     : rate      cpu tail   overlap
  depth 1     :     5094/s    0.37 s    x1.00
  depth 2     :     5100/s    0.37 s    x1.00
  depth 3     :     5098/s    0.37 s    x1.00
```

If `cpu tail` takes more than half of the time, depth 2-3 brings a visible gain; if
almost everything is `gpu stage`, there is nothing to gain — the card itself is the
bottleneck (the measurement says so and suggests `--gpu-depth 1`).

On a **Tesla T4 in Colab (2 vCPU)** the same measurement gives:

| mode | speed | gain |
|---|---:|---:|
| synchronous (as before 1.4) | 30 080/s | — |
| depth 1 | 33 691/s | 1.12× |
| depth 2 | 37 156/s | 1.24× |
| depth 3 (default) | **45 939/s** | **1.53×** |
| batch 262144, depth 2 | 42 319/s | 1.39× |

So the defaults (batch 65536, depth 3) turned out to be optimal on such a machine.
In practice: a 4-character pattern on a T4 with two cores is 16.7M attempts, about
**6 minutes**, and with `--ci` (a 16× multiplier for four letters) — under
**half a minute**.

Useful knobs:

| Option | Default | Why |
|---|---|---|
| `--gpu-batch N` | 65536 | candidates per batch. Larger means fewer synchronisation points; 262144 helps on a slow CPU |
| `--gpu-depth N` | 3 | batches in flight (1 — no overlap) |
| `--gpu-sync` | — | same as `--gpu-depth 1` |

On an **AMD Radeon RX 550** (gfx803, AMD-APP 3584.0) it reaches ≈**5400
derivations/s** against ≈178/s on one CPU core — about **30×**. The ceiling there is
ed25519 on the CPU and the 64-bit SHA-512 arithmetic of the budget gfx803 (it is
emulated).

> Every `--gpu` start compiles the OpenCL kernel in the driver: ≈10 s on gfx803.
> For a long search that is a one-off cost. `--gpu-info` needs no compilation and
> answers instantly.

---

## 8. Security

* **Offline.** The tool makes not a single network request.
* **CSPRNG.** Mnemonics and keys come from OS entropy (`RtlGenRandom` on Windows,
  `getrandom`/`/dev/urandom` on Unix), then from a ChaCha20 stream. No
  `rand()`/`srand()`.
* **Fail-closed.** If the OS entropy source is unavailable the program exits with an
  error instead of using a fallback (deterministic) generator.
* **The private key is never printed.** Only the mnemonic is shown — the owner can
  derive the key themselves.
* The executable can be built statically and run on a machine without internet.

---

## 9. Warnings

1. **About the 24-word scheme.** A service hands out **24 words =
   anchor(12) + signing(12)**: the address is built from `anchor` (words 1–12) and
   the working key comes from `signing` (words 13–24), after which the contract key
   is replaced by a `ChangePublicKey` transaction. Such a 24-word phrase is *not* a
   regular BIP39/TON mnemonic: the address comes from the first half, the key from
   the second. Our tool in `phrase` mode (`app` scheme) is deliberately simpler and
   self-consistent: **12 words** from which both the address and the key are derived
   (`FU(phrase)`), with no rotation — such an address is immediately spendable.
2. **Pick the scheme that matches your wallet.** `--scheme app` (the default)
   replicates the app derivation and matches the Telegram Wallet import;
   `--scheme ton` replicates the native TON derivation (`@ton/crypto`). Verify a
   generated phrase by importing it first (the address must match the found one) and
   only then transfer funds.
3. **`subwallet` mode is not importable** by a stock client: it will return "the
   default address". Use it only for your own client/deployment with the same
   `subwalletId`. To avoid mistakes, read the `IMPORT CHECK` block in the output: it
   states outright whether this address will appear in the wallet (`YES`/`NO`) and
   why.
4. Never give the mnemonic or the private key to third parties or services.
5. `seqno` for the address calculation is always `0` (the deployment state); the
   address does not depend on it.
6. **Purpose and responsibility.** The tool is intended solely for legitimate
   purposes (branding, testing, educational tasks). The author is not responsible
   for misuse.

---

## 10. Licenses and third-party code

* The code in `wallet_tg_miner.cpp` and `bip39_english.h` is public domain
  (use it however you like).
* **Monocypher** (`monocypher.c`, `monocypher.h`) — © Loup Vaillant, dual-licensed
  **CC0-1.0 / BSD-2-Clause**. The full text is in the header of `monocypher.h`.
* The **BIP39 English** wordlist is public domain.

---

## 11. Android app (APK)

The `android/` directory contains a full Android app with a simple UI. It uses
**the very same C++ code** (`wallet_tg_miner.cpp`, `monocypher.c`, `gpu_opencl.cpp`) —
the cryptography is not duplicated, the core is wired in through JNI.

* Fully offline: the manifest has **no permissions at all**, not even `INTERNET`.
* No Termux and no root needed — a regular APK install.
* Built for `arm64-v8a` and `armeabi-v7a`; minimum version Android 7.0 (API 24).

### What it can do

* search by the **ending** or the **beginning** of the address;
* `phrase` mode (mnemonic search; the address imports into Telegram — the default)
  and `subwallet` mode (very fast, but not importable);
* 12/24 word selection;
* an "ignore case" option (the `--ci` equivalent);
* a "use the GPU (OpenCL) if available" option;
* live progress: attempts / speed / time / probability;
* "Copy address" and "Copy phrase" buttons;
* a "Self-test" button that runs the same reference vectors as `--selftest`.

### Building the APK

Android SDK, NDK (tested with NDK 28.x) and JDK 17+ are required.

```bash
cd android
./gradlew assembleDebug        # Windows: gradlew.bat assembleDebug
```

The result is `android/app/build/outputs/apk/debug/app-debug.apk`.

If the SDK lives in a non-standard place, point to it in `android/local.properties`:

```properties
sdk.dir=/path/to/Android/Sdk
```

The project also opens and builds in Android Studio.

### Installing on a phone

```bash
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

Or simply copy the APK to the phone and open it (installing from unknown sources
must be allowed).

### How to use it

1. Enter the ending (or choose "at the beginning") — for example `qq` or `_tg`.
2. Choose what to vary: the mnemonic or `subwalletId`.
3. Press "Start search" and wait for the result; copy the address and the phrase.
4. Import the phrase into Telegram Wallet and make sure the address matches.

> **Important.** As with the CLI, use `phrase` mode (the default) for importing into
> Telegram: the address is derived from the mnemonic. `subwallet` mode is only good
> for your own client with the same `subwalletId`.

### GPU on Android

The GPU flag tries to load the OpenCL driver (`libOpenCL.so`) from the vendor paths
(`/vendor/lib64`, `/system/vendor/lib64` and so on). Most phones do not expose
OpenCL — the search then runs on the CPU automatically and the app does not crash.

### Headless checks

The app can be started without manual input — handy for scripts and on-device
checks:

```bash
# self-test
adb shell am start -n com.wallettg.miner/.MainActivity --ez selftest true

# search for the ending "qq" in subwallet mode
adb shell am start -n com.wallettg.miner/.MainActivity --es pattern qq --es mode sub

# search at the beginning in phrase mode
adb shell am start -n com.wallettg.miner/.MainActivity --es pattern TG --es place start
```

Supported extras: `pattern`, `place` (`end`/`start`), `mode` (`phrase`/`sub`),
`words` (12/24), `ci`, `gpu`, `selftest`. The result is written to logcat under the
tag `WalletTgMiner` (`WTM_SELFTEST`, `WTM_RESULT`).

---

## 12. Checking phrases from an old version

The very first builds had a defect: if the system entropy source happened to be
unavailable, the generator did not fail but "fell back" to a fixed constant. As a
result every mnemonic became a predictable function of its index in the stream —
anyone who knew about the defect could recover the key of such a phrase.

Current builds are **fail-closed**: with no OS entropy the search exits with an
error (`fatal: OS entropy source unavailable`) and deterministic data is never
substituted. The old stream is kept in the code only for verification: it is invoked
**exclusively** by the commands below and has nothing to do with `Rng::seed()`.

To check a specific phrase (for example from an old paper backup):

```bash
# the phrase directly on the command line
wallet_tg_miner --check-fallback-phrase "word1 word2 ... word12"

# or from stdin — so the phrase does not end up in the shell history
wallet_tg_miner --check-fallback-phrase - < phrase.txt
```

Exit codes: `0` — no match, `2` — the phrase was found (it is predictable, move the
funds to a new wallet), `1` — error (unparsable phrase, unknown word, bad checksum).
By default the first 100000 phrases are checked; the limit is set with `--limit N`.

In the interactive wizard on Windows the same is available without the command
line: item **2** of the menu checks a phrase, item **3** shows the demo phrase of the
old defect.

In the Android app the same is available under "Check a phrase from an old version":
the phrase is processed only on the device, is not logged, not copied and not stored
(the field is flagged as sensitive to screen capture).

Limitations:

* the check covers **only the 12-word `app` scheme** (`m/44'/607'/0'`); the 24-word
  rotation scheme (anchor + signing) is **not** checked;
* no match is **not** a guarantee: the stream is longer than the given limit;
* in `subwallet` mode the key is derived once, so only phrase #0 (its first 16 bytes)
  is dangerous.

The demo mode `--insecure-demo-fallback [--index K]` prints such a phrase and its
address; it is hidden behind `--help-dev` and is meant for developers only. Such
phrases are **predictable** — never keep funds on them.

---

## 13. Supporting the project

The project is developed in spare time. If it was useful, you can support it:

- **TON:** `UQDnTusuOEAq7qk_0tVgAujsWLjCtyoKAaSFvhxdxX8Gxrcn`

[![TON](https://img.shields.io/badge/TON-Donate-0098EA?logo=ton)](https://tonviewer.com/UQDnTusuOEAq7qk_0tVgAujsWLjCtyoKAaSFvhxdxX8Gxrcn)
