## `sources/lttng-ust/tests/utils/tap-driver.sh`
- Purpose: Automake TAP driver wrapper. Runs a test command, captures TAP output plus exit status, parses it in embedded `awk`, writes human-readable logs to `--log-file`, and writes machine-readable metadata to `--trs-file`.
- Important pieces: shell options like `--merge`, `--ignore-exit`, `--comments`, `--diagnostic-string`; embedded awk functions `setup_result_obj`, `handle_tap_plan`, `handle_tap_result`, `get_global_test_result`, `write_test_results`; result classes `PASS/FAIL/XPASS/XFAIL/SKIP/ERROR`.
- Dependencies/integration: expects `awk` via `${AM_TAP_AWK-awk}`, consumes fd 3 for log output, follows Automake `.trs` conventions such as `:global-test-result:` and `:recheck:`.
- Risks/study notes: strict `set -u` helps catch typos, but option parsing leaves mandatory vars unchecked until later; TAP parsing is deliberately defensive around late plans, duplicate plans, escaped directives, bailouts, and shell signal quirks.

## `sources/lttng-ust/tests/utils/tap.c`
- Purpose: C TAP producer library for tests. Tracks plan state, test counts, failures, TODO/skip state, emits `ok`/`not ok` lines and diagnostics.
- Important symbols: global counters (`test_count`, `e_tests`, `failures`), plan APIs `plan_no_plan`, `plan_skip_all`, `plan_tests`, result emitter `_gen_result`, diagnostic helpers `diag`, `diag_multiline`, lifecycle hooks `_tap_init`, `_cleanup`, `exit_status`.
- Dependencies/integration: pairs with `tap.h`; optionally uses `pthread_mutex_t` for thread-safe output/counters; registers `_cleanup` with `atexit` and unbuffers `stdout` to preserve TAP ordering against `stderr`.
- Risks/study notes: much behavior is process-global, so mixed test suites in one process share state; TODO failures decrement `failures`; Windows stubs `flockfile`/`funlockfile`; `diag_multiline` only flushes complete newline-terminated lines.

## `sources/lttng-ust/tests/utils/tap.h`
- Purpose: public macro/prototype layer for the C TAP library.
- Important symbols: `ok`, `ok1`, `pass`, `fail`, `skip_start`/`skip_end`; format-checked prototypes for `_gen_result`, `diag`, `skip`, `todo_start`; `plan_*` and `exit_status`.
- Dependencies/integration: relies on GNU or C99 variadic macros; uses GCC/Clang `__attribute__((format(...)))` and `noreturn`; intended to be included by C test sources that link against `tap.c`.
- Risks/study notes: macro signatures differ between GNU and plain C99 branches; `skip_start` expands to control-flow with `continue`, so it must be used inside loops.

## `sources/lttng-ust/tests/utils/tap.sh`
- Purpose: Bash TAP helper library mirroring the C TAP library for shell-based tests.
- Important symbols: planning functions `plan_no_plan`, `plan_skip_all`, `plan_tests`; assertions `ok`, `okx`, `is`, `isnt`, `like`, `unlike`, `pass`, `fail`; lifecycle `_cleanup`, `_exit_status`, `_exit`; TODO mode uses global `TODO`.
- Dependencies/integration: intended to be sourced; installs `trap _exit EXIT`; uses Bash-only features like `[[ ]]`, `${PIPESTATUS[@]}`, `caller`, regex matching, and `${var//.../...}` substitution.
- Risks/study notes: there is a visible option-parsing bug using `$_opt` inside `getopts` while the variable declared is `opt`; `pass`/`fail` invert into `ok 0`/`ok 1` because this library treats shell exit code `0` as success; state is entirely global.

## `sources/lttng-ust/tests/utils/utils.sh`
- Purpose: shared shell bootstrap for test scripts, setting canonical source/build directories and normalized OS type.
- Important symbols/config: exports `UST_TESTS_SRCDIR`, `UST_TESTS_BUILDDIR`, `UST_OS_TYPE`; prefers resolved absolute path via `readlink -f`; uses `set -u`.
- Dependencies/integration: meant to be sourced by shell tests before they reference test assets or build artifacts.
- Risks/study notes: OS normalization is intentionally coarse (`linux`, `darwin`, `mingw`, `cygwin`, `freebsd`, `unsupported`); if `readlink -f` is absent, relative paths remain.

## `sources/lttng-ust/tools/Makefile.am`
- Purpose: Automake fragment declaring installed tool scripts.
- Important symbols/config: `dist_bin_SCRIPTS = lttng-gen-tp`.
- Dependencies/integration: ties the `lttng-gen-tp` script into `make dist` and installation under `bindir`.
- Risks/study notes: extremely small, but packaging/install behavior depends on Automake conventions elsewhere.

## `sources/mold/.github/FUNDING.yml`
- Purpose: GitHub funding metadata.
- Important symbols/config: only `github: [rui314]` is populated; all other sponsor channels are placeholders.
- Dependencies/integration: consumed by GitHub, not by build/runtime code.
- Risks/study notes: operational metadata only; no code-path impact.

## `sources/mold/.github/workflows/build-all.yml`
- Purpose: scheduled/manual GitHub Actions workflow to build release tarballs across Linux architectures plus Windows, but only when main has changed since the last successful run.
- Important symbols/config: `check-changes` job uses `gh run list` and `gh api`; Linux matrix covers `x86_64`, `aarch64`, `arm`, `riscv64`, `ppc64le`, `s390x`, `loongarch64`; Windows uses `cmake -T clangcl`.
- Dependencies/integration: calls repo script `./dist.sh`, uploads `dist/mold-*`; relies on Podman, QEMU, GHCR login, GitHub CLI, `jq`.
- Risks/study notes: change detection is workflow-history based rather than source-tree diff based; Windows artifact naming depends on `TAG`, which is not defined in this workflow, so filename expansion may yield an empty version.

## `sources/mold/.github/workflows/build-native.yml`
- Purpose: simpler push/manual workflow building native tarballs for `x86_64`, `aarch64`, and `arm`.
- Important symbols/config: matrix over three targets; Linux-only; uploads tarball artifacts with compression disabled.
- Dependencies/integration: uses `./dist.sh`, Podman, GHCR login.
- Risks/study notes: no test-only fast path; always builds full distribution artifacts on every push.

## `sources/mold/.github/workflows/ci.yml`
- Purpose: main CI matrix for correctness and portability: ASan/TSan builds, MSan container build, multi-arch tests, distro containers, macOS, Windows, MSYS2, and FreeBSD.
- Important symbols/config: global `UBSAN_OPTIONS`; sanitizer toggles via CMake (`-DMOLD_USE_ASAN`, `-DMOLD_USE_TSAN`); cross-arch job installs extra toolchains; failures upload the build tree minus `CMakeFiles`.
- Dependencies/integration: invokes `install-build-deps.sh`, `install-cross-tools.sh`, `.github/workflows/install-extras.sh`, `.github/workflows/run-msan.sh`; uses `ctest`.
- Risks/study notes: coverage is broad but heterogeneous, so failures can come from toolchain packaging rather than mold code; macOS and Windows jobs build only, not test.

## `sources/mold/.github/workflows/install-extras.sh`
- Purpose: CI provisioning script for extra cross toolchains and emulators not covered by distro packages.
- Important symbols/config: installs RISC-V 32-bit, LoongArch64, ARM big-endian, AArch64 big-endian, SH4 big-endian toolchains, and Intel SDE; creates compatibility symlinks/wrapper launchers under `/usr/bin` and `/usr/local/bin`.
- Dependencies/integration: fetched by CI multi-arch job; relies on `wget`, `tar`, GitHub release artifacts, Bootlin toolchains, Intel download mirror.
- Risks/study notes: heavy dependence on remote binary URLs and hardcoded version timestamps; wrapper scripts are written with raw shell command text, so correct quoting/path assumptions matter.

## `sources/mold/.github/workflows/release-assets.yml`
- Purpose: tag-triggered release pipeline that builds Linux and Windows artifacts and uploads them to a GitHub Release, creating a draft release if needed.
- Important symbols/config: trigger `tags: ['v[0-9]*']`; `TAG=${{ github.ref_name }}`; publish job uses `gh release view/create/upload --clobber`.
- Dependencies/integration: reuses `./dist.sh` and the Windows CMake packaging logic; merges downloaded artifacts into `dist/`.
- Risks/study notes: assumes GitHub CLI is available on runner; artifact naming between Linux and Windows must stay stable for release upload to be predictable.

## `sources/mold/.github/workflows/run-msan.sh`
- Purpose: builds a MemorySanitizer-capable container image, compiles instrumented libc++/libc++abi/libunwind, then builds/tests mold against that toolchain.
- Important symbols/config: distinguishes local image vs GHCR-cached image; configures mold with `-DMOLD_USE_MSAN=ON`, `-DMOLD_STDLIB_PREFIX=/msan`, `-DMOLD_USE_MIMALLOC=0`, `-DMOLD_USE_SYSTEM_TBB=1`, `-DMOLD_USE_MOLD=1`.
- Dependencies/integration: Podman-based; depends on Clang/LLVM 20 in container and source build of LLVM 21 runtimes.
- Risks/study notes: expensive and network-heavy; mounts repo read-only into container, so all build artifacts stay ephemeral inside container FS.

## `sources/mold/.github/workflows/update-manpage.yml`
- Purpose: regenerates `docs/mold.1` from `docs/mold.md` on main-branch pushes touching the markdown or by manual dispatch.
- Important symbols/config: installs `ronn`, configures git author, commits only if staged diff exists.
- Dependencies/integration: GitHub Actions automation around repository docs; pushes directly to `main`.
- Risks/study notes: direct auto-push can race with other branch protection or concurrent pushes; this is docs maintenance, not build logic.

## `sources/mold/CMakeLists.txt`
- Purpose: top-level build definition for mold. Configures executable, bundled/system dependencies, sanitizer/LTO/static options, generated config/git-hash files, per-target template instantiation, tests, and install rules.
- Important symbols/config: project version `2.41.0`; options like `MOLD_USE_MOLD`, `MOLD_LTO`, `MOLD_USE_ASAN/TSAN/MSAN`, `MOLD_MOSTLY_STATIC`, `MOLD_USE_MIMALLOC`, `MOLD_USE_SYSTEM_TBB`; target list `MOLD_TARGETS`; custom target `git_hash`; helper `mold_instantiate_templates`.
- Dependencies/integration: uses CMake modules (`CheckSymbolExists`, `CTest`, `GNUInstallDirs`), bundled third-party libs (`zlib`, `blake3`, `zstd`, `mimalloc`, `tbb`), platform-specific source selection, and generated `config.h`.
- Risks/study notes: template-instantiation strategy is central to build scalability and reproducibility; options intentionally avoid feature toggles; some paths are platform-specific and sanitizer-specific, so small changes can affect portability widely.

## `sources/mold/dist.sh`
- Purpose: reproducible release-packaging script that builds `mold-$version-$arch-linux.tar.gz` inside pinned Podman images, optionally cross-architecture under QEMU.
- Important symbols/config: architecture dispatch, per-arch container recipes pinned to old Debian or distro snapshots, `SOURCE_DATE_EPOCH` from git commit time, two-stage build (`cmake`, install, rebuild with `MOLD_USE_MOLD=1`), deterministic tarball creation.
- Dependencies/integration: reads version from `CMakeLists.txt`, clones bare `.git` if missing, uses Podman, Git, CMake, Clang, and archive toolchains built or installed in-container.
- Risks/study notes: reproducibility and supply-chain hardening drive most design choices; script is sensitive to remote archive availability and snapshot URLs; `setarch linux32` is used to avoid wrong `uname -m` inside ARM32 container.

## `sources/mold/install-build-deps.sh`
- Purpose: distro-dispatching helper to install packages needed to build mold.
- Important symbols/config: uses `/etc/os-release` `ID`; package manager branches for Debian-family, Fedora/RHEL-family, openSUSE, Gentoo, Arch, Alpine, FreeBSD, etc.
- Dependencies/integration: used in CI and likely local contributor setup; installs compilers, CMake, and a few platform-specific prerequisites.
- Risks/study notes: package coverage is pragmatic rather than exhaustive; unknown distros fail hard; exact package names encode tested assumptions about distro naming.

## `sources/mold/install-cross-tools.sh`
- Purpose: Debian-family helper installing cross GCC/G++ packages and `qemu-user` for cross-target testing.
- Important symbols/config: apt install list covers `i686`, `aarch64`, `arm`, `riscv64`, `powerpc`, `powerpc64`, `powerpc64le`, `s390x`, `sparc64`, `m68k`, `sh4`.
- Dependencies/integration: supports `-DMOLD_ENABLE_QEMU_TESTS=1` workflows noted in comments and is called from CI.
- Risks/study notes: distro support is intentionally narrow; relies on package names staying stable in Debian/Ubuntu repos.

## `sources/mold/lib/aho-corasick.cc`
- Purpose: substring/glob fast path implementation using an Aho-Corasick trie for patterns simple enough to reduce to anchored/unanchored substring search.
- Important symbols: `AhoCorasick::can_handle`, `add`, `compile`, `find`, internal `TrieNode`, `fix_suffix_links`, `fix_values`; sentinel `'\0'` encodes start/end anchoring.
- Dependencies/integration: used by `Glob` in `glob.cc` as a faster matcher when patterns lack complex glob metacharacters.
- Risks/study notes: `fix_suffix_links` is recursive, so compile cost scales with trie depth; value propagation keeps the maximum associated value, matching `Glob`’s priority semantics.

## `sources/mold/lib/atomics.h`
- Purpose: relaxed-default wrapper around `std::atomic`.
- Important symbols: template `Atomic<T>`, relaxed `store/load`, operator overloads, `test_and_set` fast-path optimization.
- Dependencies/integration: widely used in `lib.h` for counters, hash map slots, HyperLogLog buckets, etc.
- Risks/study notes: defaulting everything to `memory_order_relaxed` is a deliberate performance choice and only safe because higher-level algorithms add explicit acquire/release where needed.

## `sources/mold/lib/bitvector.h`
- Purpose: compact bitset utility with proxy element access and a few in-place boolean/shift operations.
- Important symbols: `BitvectorProxy`, `Bitvector`, `operator|=`, `operator&=`, `operator<<=` constrained to one-bit shift, `operator[]`.
- Dependencies/integration: core data structure for `MultiGlob` NFA simulation.
- Risks/study notes: `resize()` clears contents; `operator<<=` asserts `n == 1`, so it is not a general shift container.

## `sources/mold/lib/compress.cc`
- Purpose: multithreaded zlib and zstd compressors that shard input, compress shards independently, and concatenate results into valid streams.
- Important symbols: `Compressor`, `ZlibCompressor`, `ZstdCompressor`, `split`, `zlib_compress`, `zstd_compress`, `write_to`; shard size is 1 MiB.
- Dependencies/integration: depends on TBB parallel loops plus `zlib`/`zstd`; exposed through declarations in `lib.h`.
- Risks/study notes: compression ratio is intentionally traded for parallelism; zlib path contains a compatibility workaround for old `libbacktrace` bugs around `Z_SYNC_FLUSH`; ownership of shard buffers is manual via destructor.

## `sources/mold/lib/config.h.in`
- Purpose: template for generated compile-time configuration header.
- Important symbols/config: version/libdir macros, first target, booleans for host features (`HAVE_MADVISE`, `HAVE_UNAME`), allocator config, and per-target support macros.
- Dependencies/integration: filled by CMake `configure_file` and included via generated `config.h`.
- Risks/study notes: target availability is build-generated, so code can compile conditionally across different configured target subsets.

## `sources/mold/lib/crc32.cc`
- Purpose: parallel CRC32 computation and CRC-forging helper used for generating chosen trailing CRCs.
- Important symbols: `crc32_solve`, `compute_crc32`; shard size 1 MiB.
- Dependencies/integration: uses `zlib` `crc32`/`crc32_combine`; referenced from `lib.h`.
- Risks/study notes: `crc32_solve` relies on CRC polynomial algebra and assumes appending 4 bytes is acceptable for target file format; comments mention use for `--separate-debug-file`.

## `sources/mold/lib/demangle.cc`
- Purpose: language-specific symbol demangling helpers for C++ and Rust.
- Important symbols: `demangle_cpp`, `demangle_rust`; thread-local reusable buffers.
- Dependencies/integration: uses `abi::__cxa_demangle` off Windows and bundled `rust-demangle`; returns `std::optional<std::string_view>`.
- Risks/study notes: returned string views point into thread-local buffers with limited lifetime; Windows C++ demangling is explicitly unimplemented.

## `sources/mold/lib/filepath.cc`
- Purpose: platform-specific retrieval of the current executable path.
- Important symbols: `get_self_path`.
- Dependencies/integration: uses `/proc/self/exe` on most Unix, `sysctl` on FreeBSD; Apple/Windows currently hard-fail.
- Risks/study notes: platform support is intentionally incomplete here; callers must not expect success on macOS/Windows.

## `sources/mold/lib/gentoo-test.sh`
- Purpose: empirical integration test harness that builds a chosen Gentoo package inside Podman once with mold and once with system `ld`, then stores logs under `gentoo/$git_hash/{success,failure}`.
- Important symbols/config: builds/uses `mold-gentoo` image, extracts git hash from `./dist/mold --version`, skips known broken `dev-libs/concurrencykit`.
- Dependencies/integration: operational script for broader ecosystem validation, not core build.
- Risks/study notes: depends on a prebuilt `./dist/mold`; command strings are large and shell-quoted inline; compares behavior informally through success/failure logs, not structured diffs.

## `sources/mold/lib/glob.cc`
- Purpose: high-performance multi-pattern glob matcher combining a custom bitvector NFA engine and Aho-Corasick fast path.
- Important symbols: `parse_glob`, `MultiGlob::add/compile/find`, `Glob::add/find`; supports `*`, `?`, bracket classes/ranges, escapes, negation via `!` or `^`.
- Dependencies/integration: depends on `Bitvector`, `AhoCorasick`, `ranges::stable_sort`, `std::once_flag`; used for symbol pattern matching in version scripts and dynamic lists.
- Risks/study notes: invalid glob syntax returns `false` from `add`; match priority is encoded by sorting patterns by descending associated value and returning the first accepting terminal bit.

## `sources/mold/lib/hyperloglog.cc`
- Purpose: HyperLogLog cardinality estimate implementation.
- Important symbols: `HyperLogLog::get_cardinality`, constants `NBUCKETS=2048`, `ALPHA=0.79402`.
- Dependencies/integration: bucket updates/merges are declared inline in `lib.h`; this file provides only the estimator.
- Risks/study notes: no small-range bias correction is visible here, so estimate quality depends on how the surrounding code uses it.

## `sources/mold/lib/integers.h`
- Purpose: endian-aware, unaligned-safe integer wrapper types for reading/writing binary file structures portably.
- Important symbols: template `Integer<T,is_le,size>`, aliases like `ul16`, `ub32`, `ul24`, signed/unsigned fixed-width aliases, helpers for native-endian detection and byte swap.
- Dependencies/integration: foundational ABI/binary tooling layer used throughout mold for ELF structures and serialized data.
- Risks/study notes: 24-bit special case is handled manually; code assumes compile-time byte-order macros are available or derives them from `__BYTE_ORDER__`; correctness here is critical to cross-linking and archive alignment safety.

## `sources/mold/lib/lib.h`
- Purpose: central shared header for utility code, data structures, algorithms, and forward declarations used across mold.
- Important symbols: hashing helpers, `Counter`, `Timer`/`TimerRecord`, alignment/bit/ULEB/SLEB helpers, `ConcurrentMap`, `HyperLogLog`, `AhoCorasick`, `MultiGlob`, `Glob`, demangle/compress/tar/random declarations.
- Dependencies/integration: pulls in TBB, filesystem, mmap/platform headers, bundled xxHash, and internal headers `atomics.h`, `integers.h`, `bitvector.h`; effectively the common infrastructure surface for the linker.
- Risks/study notes: `ConcurrentMap` is performance-critical and capacity-sensitive, aborting on saturation; many helpers assume power-of-two alignment or relaxed atomics semantics; this header is dense and worth studying before architecture backends.

## `sources/mold/lib/perf.cc`
- Purpose: implementation of statistics counters and nested timing records.
- Important symbols: `Counter::print`, `TimerRecord::stop`, `print_timer_records`, platform-specific `get_usage`.
- Dependencies/integration: uses TBB concurrent containers and OS-specific CPU usage APIs; paired with declarations in `lib.h`.
- Risks/study notes: parent-child timer relationships are partially reconstructed post hoc by interval containment, not only by explicit parent pointers, so overlapping scopes matter.

## `sources/mold/lib/random.cc`
- Purpose: fills a buffer with random bytes using `std::random_device`.
- Important symbols: `get_random_bytes`.
- Dependencies/integration: thin helper declared in `lib.h`.
- Risks/study notes: quality and blocking characteristics inherit from the standard library/backend; code copies a final partial `u32` for tail bytes.

## `sources/mold/lib/siphash.h`
- Purpose: header-only SipHash implementation template supporting 64-bit or 128-bit outputs and different round counts.
- Important symbols: `SipHashTmpl<C_ROUNDS,D_ROUNDS,OUTLEN>`, typedefs `SipHash`, `SipHash128`, `SipHash13`, `SipHash13_128`.
- Dependencies/integration: standalone implementation with endian-safe read/write; no namespace wrapper in this file.
- Risks/study notes: not marked `#pragma once`; state uses `uint8_t sum`, so message length tracked mod 256, which matches SipHash’s final block length encoding but is worth verifying when studying large-message behavior.

## `sources/mold/lib/tar.cc`
- Purpose: creates tar archives with PAX path headers, used for mold’s reproducibility bundle output.
- Important symbols: `UstarHeader`, `finalize`, `encode_path`, `TarWriter::open`, `append`, destructor.
- Dependencies/integration: uses `path_clean` and `align_to` from shared utilities; Windows maps `ftruncate` to `_chsize_s`.
- Risks/study notes: always emits a PAX header even for short names; `append` rewrites trailing two zero blocks by truncating/expanding the file after each append, which is simple but not streaming-optimal.

## `sources/mold/lib/update-git-hash.cmake`
- Purpose: CMake script to generate `mold-git-hash.h` without invoking `git`.
- Important symbols/config: reads `.git/HEAD`, resolves loose refs or `packed-refs`, writes `#define MOLD_GIT_HASH "..."` or empty contents.
- Dependencies/integration: invoked by custom target `git_hash` in top-level `CMakeLists.txt`.
- Risks/study notes: assumes standard `.git` layout and simple packed-refs matching; intentionally updates the output file only when contents change to avoid needless rebuilds.

## `sources/mold/src/arch-arm32.cc`
- Purpose: ARM32 backend covering relocation decoding/encoding, PLT/thunk generation, `.eh_frame` handling, `.ARM.exidx` synthesis, TLS relaxations, and BE8 instruction byte swapping.
- Important symbols: `get_addend`, `write_addend`, `write_plt_header/entry`, `InputSection::apply_reloc_alloc/nonalloc/scan_relocations`, `Thunk::copy_buf`, `Arm32ExidxSection`, `arm32be_swap_bytes`.
- Dependencies/integration: specialized through `using E = MOLD_TARGET`; deeply depends on generic linker abstractions (`Context`, `Symbol`, `InputSection`, `Thunk`) and ARM relocation enums/instruction encodings.
- Risks/study notes: ARM/Thumb interworking and thunk selection dominate complexity; TLSDESC relaxation rewrites live instruction sequences; big-endian support is BE8-only and relies on mapping symbols `$a/$t/$d` to distinguish code/data correctly.

## `sources/mold/src/arch-arm64.cc`
- Purpose: ARM64 backend implementing relocations, PLT/thunks, `.eh_frame` relocations, GOT/TLS relaxations, and thunk size shrinking for short/long branch stubs.
- Important symbols: `write_adrp`, `write_adr`, `write_movn_movz`, `InputSection::apply_reloc_alloc/nonalloc/scan_relocations`, `Thunk::shrink_size/copy_buf`, `write_plt_*`.
- Dependencies/integration: uses generic linker scaffolding and ARM64 relocation semantics; relies on page-based address calculations and optional relaxation when `ctx.arg.relax` is enabled.
- Risks/study notes: many optimizations rewrite instruction pairs in place (`ADRP+ADD` to `ADR`, GOT load to immediate address calc, TLSDESC relaxations); correctness depends on validating neighboring relocations and matching register usage.

## `sources/mold/src/arch-i386.cc`
- Purpose: i386 backend handling relocations, PIC vs non-PIC PLT generation, GOT/GOT32X relaxations, TLS GD/LD/TLSDESC relaxations, and `.eh_frame` handling.
- Important symbols: `get_addend`, `write_addend`, `write_plt_header/entry`, helpers `relax_got32x`, `relax_gd_to_le`, `relax_ld_to_le`, `relax_tlsdesc_to_ie/le`, plus `apply_reloc_*` and `scan_relocations`.
- Dependencies/integration: uses generic linker core plus x86-specific relocation/instruction encodings; PLT shape depends on `ctx.arg.pic`.
- Risks/study notes: several relocations require inspecting or rewriting surrounding instruction bytes, so backend correctness depends on compiler-emitted instruction patterns; static linking forces some TLS relaxations because libc may not provide `__tls_get_addr`.

## `sources/mold/src/arch-loongarch.cc`
- Purpose: LoongArch backend covering relocations, PLT, EH-frame relocations, linker relaxation/shrinking, GOT/TLS/TLSDESC handling, and ABI-specific PC-relative address encodings.
- Important symbols: page/hi20/higher helpers, immediate-field writers (`write_k12`, `write_j20`, etc.), `is_relaxable_got_load`, `apply_reloc_*`, `scan_relocations`, `shrink_section`.
- Dependencies/integration: heavily tied to generic relocation-shrinking infrastructure via `RelocDelta`; comments note ABI/compiler quirks such as TLSLD behaving like TLSGD.
- Risks/study notes: this backend is unusually relaxation-heavy; instruction deletion and relocation delta tracking are critical; several paths accept ABI/compiler reality over spec purity, especially around TLS and `R_LARCH_PCALA_LO12`.

## `sources/mold/src/arch-m68k.cc`
- Purpose: m68k backend implementing relocations, PLT generation, GOT/TLS relocations, and `.eh_frame` relocation handling.
- Important symbols: `write_plt_header/entry`, `apply_reloc_alloc/nonalloc`, `scan_relocations`, size-checked write helpers for 8/16/32-bit relocations.
- Dependencies/integration: simpler than newer backends; uses generic linker abstractions and big-endian integer wrappers (`ub16`, `ub32`).
- Risks/study notes: backend explicitly rejects GNU `ifunc` on m68k; otherwise logic is relatively direct, making it a good contrast point when studying more complex TLS and relaxation-heavy targets.
