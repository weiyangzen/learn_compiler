## `sources/mold/third-party/zlib/zutil.c`
- **Purpose / symbols:** Core zlib utility implementation: `z_errmsg`, `zlibVersion()`, `zlibCompileFlags()`, `zError()`, optional debug hooks, fallback `zmem*()` helpers, and default/special-case allocators `zcalloc()` / `zcfree()`. `zlibCompileFlags()` encodes ABI-relevant compile-time traits like integer widths, `z_off_t` size, WinAPI, CRC table mode, gzip support, and snprintf/vsnprintf behavior.
- **Dependencies / role / risks / notes:** Depends on internal headers `zutil.h` and optionally `gzguts.h`; integrates with all compression/decompression code via error strings, memory helpers, and allocator macros. Risk is mainly legacy portability code: 16-bit DOS/Turbo C branches use pointer normalization tables and are explicitly not concurrency-safe; fallback `malloc(items * size)` lacks overflow checks by modern standards. Study `ERR_MSG`, `Z_SOLO`, `HAVE_MEMCPY`, and `MY_ZCALLOC` paths together with `zutil.h`.

## `sources/mold/third-party/zlib/zutil.h`
- **Purpose / symbols:** Internal zlib configuration header, not public API. Defines visibility (`ZLIB_INTERNAL`), local typedefs (`uch`, `ush`, `ulg`), `ERR_MSG`, `ERR_RETURN`, defaults like `DEF_WBITS` / `DEF_MEM_LEVEL`, memory helpers/macros (`zmemcpy`, `zmemcmp`, `zmemzero`), debug tracing macros, allocator prototypes, and `ZSWAP32`.
- **Dependencies / role / risks / notes:** Depends on public `zlib.h` plus libc headers when `STDC` and not `Z_SOLO`; also contains extensive platform detection (`OS_CODE`, `F_OPEN`, MSDOS/OS2/VMS/etc). It is the internal ABI/config nexus for the bundled zlib; compile-time macros here directly change codegen and exported behavior. Risk is macro-heavy portability logic and hidden coupling to build flags; study it before reading any other zlib `.c` file.

## `sources/mold/third-party/zstd/.cirrus.yml`
- **Purpose / configuration:** Cirrus CI job for FreeBSD 14.2. Installs `gmake` and `coreutils`, then runs `gmake -j all` with `MOREFLAGS="-Werror"` followed by `gmake check`.
- **Integration / risks / notes:** Complements GitHub Actions by covering FreeBSD and strict warnings. ABI/tooling relevance is build-system portability rather than runtime code. Risk is narrow coverage: one image family, one warning profile, no matrix over compilers or sanitizer modes.

## `sources/mold/third-party/zstd/.github/dependabot.yml`
- **Purpose / configuration:** Enables weekly Dependabot updates for the `github-actions` ecosystem from repository root.
- **Integration / risks / notes:** Keeps pinned workflow actions current, which matters because CI logic here depends heavily on third-party actions. Scope is intentionally minimal; it does not manage package-manager dependencies or containers.

## `sources/mold/third-party/zstd/.github/workflows/android-ndk-build.yml`
- **Purpose / configuration:** GitHub Actions workflow that validates Android cross-builds using NDK `27.0.12077973`. It installs JDK 17, Android SDK/NDK, exports LLVM toolchain binaries, then builds with `aarch64-linux-android21-clang`.
- **Integration / risks / notes:** Covers mobile/toolchain compatibility for the top-level `Makefile`. ABI relevance is strong: target triple, `AR/RANLIB/STRIP`, and Android API level `21` affect produced binaries. Risk is narrow target coverage: only one Android arch/API, and it builds but does not run tests.

## `sources/mold/third-party/zstd/.github/workflows/commit.yml`
- **Purpose / configuration:** Main commit/PR CI for `dev`, split into short tests and regression testing. Exercises license checks, C standard compatibility (`c99`, `c11`, `gnu90`, etc.), multiple cross-compilers/architectures, `check`, `regressiontest`, `cxxtest`, legacy/longmatch tests, and `libzstd-nomt`.
- **Integration / risks / notes:** This is a central health gate for upstream-style maintenance and catches build regressions across ABI/toolchain variants. It depends on top-level make targets and `tests/regression/*`; caching is used for regression data. Risk: some action refs are unpinned (`actions/checkout@v4`), and container usage is declared but steps mostly run on the host.

## `sources/mold/third-party/zstd/.github/workflows/dev-long-tests.yml`
- **Purpose / configuration:** Long-running CI suite for PRs to `dev`, `release`, and `actionsTest`, with concurrency cancellation. Covers `make test`, macOS, 32-bit runs, sanitizer builds (`asan`, `ubsan`, `msan`, `tsan`), fuzzing, OSS-Fuzz CIFuzz, QEMU ARM, Windows MinGW long tests, and valgrind.
- **Integration / risks / notes:** This is the deep correctness/stability net around zstd’s core code and build permutations. It depends heavily on top-level make targets, special env vars like `FUZZER_FLAGS`, `ZSTREAM_TESTTIME`, and selective external-library disabling for MSan. Risk is high CI complexity and long feedback loops; comments document known unsupported combinations such as UBSan+32-bit clang under GitHub CI.

## `sources/mold/third-party/zstd/.github/workflows/dev-short-tests.yml`
- **Purpose / configuration:** Faster CI lane emphasizing build/system integration coverage: Linux kernel freestanding port, benchmarking build, 32-bit `check`, C89/gnu90/c99 compatibility, dynamic library builds, CMake/Meson/Visual Studio/MSYS/Cygwin, external compressor combinations, binary size limits, minimal decompressor macro variants, QEMU cross-runs, pkg-config, PGO, Intel CET, and `icx`.
- **Integration / risks / notes:** This workflow is the broadest build-matrix description in the repo and effectively documents supported toolchains and packaging surfaces. It depends on the top-level `Makefile`, CMake/Meson build trees, Windows solution files, and contrib subprojects. Risk is maintenance burden: many distro/package assumptions, hand-written cross files, and significant surface for bitrot.

## `sources/mold/third-party/zstd/.github/workflows/nightly.yml`
- **Purpose / configuration:** Scheduled/push nightly workflow running a basic regression setup: build `programs/zstd`, then `make -C tests/regression test`. The file also preserves a large commented list of longer tests once used or considered for nightly.
- **Integration / risks / notes:** Acts as a lightweight background regression signal for `dev`/`release`. The commented block is useful research context because it shows historical/optional validation areas. Risk is that current nightly coverage is much thinner than the comments suggest.

## `sources/mold/third-party/zstd/.github/workflows/publish-release-artifacts.yml`
- **Purpose / configuration:** Release workflow that archives the tagged source tree, derives `VERSION` from tag names like `v1.2.3`, emits `.tar.zst` and `.tar.gz`, creates SHA-256 sums, optionally signs artifacts with a GPG key from secrets, and publishes via `skx/github-action-publish-binaries`.
- **Integration / risks / notes:** This is the release-packaging pipeline, so it is directly relevant to distributed source artifacts and reproducibility. It depends on tag naming convention, `git archive`, installed `zstd`/`gzip`/`gpg`, and secrets presence. Risk: checkout action comment says `tag=v3` while pinned commit may not obviously reflect that; signing is optional, so unsigned releases are possible if secrets are absent.

## `sources/mold/third-party/zstd/.github/workflows/scorecards.yml`
- **Purpose / configuration:** Runs OSSF Scorecards on `dev`, on schedule, and on branch protection changes. Uploads SARIF results as both artifact and GitHub code-scanning data.
- **Integration / risks / notes:** Pure supply-chain/security metadata workflow; no effect on core zstd binaries, but relevant to repository hygiene and provenance. Limited to `facebook/zstd` via `if:` guard.

## `sources/mold/third-party/zstd/.github/workflows/windows-artifacts.yml`
- **Purpose / configuration:** Builds Windows release ZIPs for `mingw64` and `mingw32`, statically linking a separately cloned zlib `v1.2.11`. Uses `build_package.bat`, renames `bin/` into tagged artifact directories, zips with `7z`, and uploads artifacts.
- **Integration / risks / notes:** Produces Windows-distributable binaries rather than source archives; ABI/tooling relevance is strong because it bakes in static zlib and MinGW toolchains. Risks: external `git clone` of an old fixed zlib version, and packaging correctness depends on batch script behavior not shown here.

## `sources/mold/third-party/zstd/Makefile`
- **Purpose / symbols:** Primary build/test orchestrator for zstd. Defines main directories, default targets (`lib-release`, `zstd-release`), convenience targets (`all`, `check`, `test`, `examples`, `contrib`, `install`, `clean`), many compiler/arch test targets, sanitizer flows, apt install helpers, and CMake/Meson/C standard compatibility targets.
- **Dependencies / role / risks / notes:** This file is the integration spine for library, programs, tests, contrib tools, and CI workflows. Key knobs include `MOREFLAGS`, `CFLAGS`, `CC`, `QEMU_SYS`, `FUZZER_FLAGS`, `HAVE_LZ*`, and OS detection for install support. Risk is very high conditional complexity and many distro-specific assumptions; as research, trace how CI targets map back into this file before reading sub-Makefiles.

## `sources/mold/third-party/zstd/Package.swift`
- **Purpose / configuration:** Swift Package Manager manifest exposing `libzstd` as a C library product for Apple platforms (`macOS 10.10`, `iOS/tvOS 9`). It builds the `lib` subtree from `common`, `compress`, `decompress`, and `dictBuilder`, with GNU11/C++14 language standards.
- **Integration / risks / notes:** This is a packaging surface, not core logic; it maps zstd’s C sources into SwiftPM without tests or executable products. Risk is divergence from Make/CMake/Meson defaults since only a subset of build-time flags is represented here.

## `sources/mold/third-party/zstd/contrib/diagnose_corruption/Makefile`
- **Purpose / configuration:** Builds `check_flipped_bits` against `../../lib/libzstd.a` with strict warning flags and direct include paths into zstd internals. `all` defaults to the tool; `clean` removes the binary.
- **Integration / risks / notes:** Small contrib harness for corruption diagnosis, not part of default library/program builds except via top-level `contrib`. Risk is tight coupling to in-tree layout and static library availability.

## `sources/mold/third-party/zstd/contrib/diagnose_corruption/check_flipped_bits.c`
- **Purpose / symbols:** Brute-force corruption analysis tool: reads a compressed input, optionally loads dictionaries (`-d` single file or `-D` dict directory keyed by frame dict ID), then tests every bit flip and every byte substitution to see which mutations still decompress. Main symbols are `stuff_t`, `readFile()`, `readDict()`, `readDictByID()`, `test_decompress()`, `perturb_bits()`, and `perturb_bytes()`.
- **Dependencies / role / risks / notes:** Uses static-linking-only zstd APIs including `ZSTD_DCtx`, `ZSTD_DDict`, `ZSTD_getDictID_fromFrame`, `ZSTD_decompressStream`, and error-code introspection. It is a diagnostic/fuzz-adjacent tool for studying decompressor robustness and dictionary mismatches. Risks are performance and memory ownership: perturbing every byte/value is extremely expensive, `free_stuff()` forgets `perturbed`, and `assert`/`exit`-style error handling is blunt.

## `sources/mold/third-party/zstd/contrib/externalSequenceProducer/Makefile`
- **Purpose / configuration:** Builds the `externalSequenceProducer` demo from `sequence_producer.c`, `main.c`, and `libzstd.a`, with include paths into `lib`, `compress`, and `common`.
- **Integration / risks / notes:** Demonstrates the block-level external sequence producer API and depends on internal compressor headers, so it is more of an advanced sample than a stable API client. Cleanup also wipes the lib subtree via `make -C $(LIBDIR) clean`.

## `sources/mold/third-party/zstd/contrib/externalSequenceProducer/main.c`
- **Purpose / symbols:** Sample program registering `simpleSequenceProducer` on a `ZSTD_CCtx`, enabling fallback with `ZSTD_c_enableSeqProducerFallback`, compressing a file, then validating round-trip decompression. Uses `CHECK` macro, `ZSTD_registerSequenceProducer()`, `ZSTD_compress2()`, and `ZSTD_decompress()`.
- **Dependencies / role / risks / notes:** Depends on static-linking-only zstd APIs plus the companion producer header. Its integration role is educational: shows the minimal external-sequence hook-up path. Risks: pervasive `assert()` means malformed input or allocation failures abort; file sizing via `ftell()` is not robust for very large files or errors.

## `sources/mold/third-party/zstd/contrib/externalSequenceProducer/sequence_producer.c`
- **Purpose / symbols:** Implements `simpleSequenceProducer()`, a toy match finder using internal compressor helpers from `zstd_compress_internal.h`. It hashes 4-byte positions into a fixed table, emits `ZSTD_Sequence` entries when matches satisfy `ZSTD_MINMATCH_MIN` and `windowSize`, and always appends a terminal literals-only sequence.
- **Dependencies / role / risks / notes:** Strongly coupled to zstd internals: `BYTE`, `U32`, `ZSTD_hashPtr()`, `ZSTD_count()`, and sequence layout. Good for studying the external-sequence ABI boundary and what a producer must guarantee. Risk: ignores `outSeqsCapacity`, uses a tiny fixed hash, and is correctness/demo oriented rather than production safe.

## `sources/mold/third-party/zstd/contrib/externalSequenceProducer/sequence_producer.h`
- **Purpose / symbols:** Declares `simpleSequenceProducer()` and includes `zstd.h` with `ZSTD_STATIC_LINKING_ONLY` enabled.
- **Integration / risks / notes:** Thin ABI bridge between the demo main program and the producer implementation. Header guard name `MATCHFINDER_H` is generic and not obviously project-scoped.

## `sources/mold/third-party/zstd/contrib/freestanding_lib/freestanding.py`
- **Purpose / symbols:** Generator for a freestanding zstd source tree. Major pieces are `PartialPreprocessor` for hardwiring simple `#if/#ifdef` logic, `Freestanding` for copying/filtering/rewrite passes, and CLI options for defines, undefines, replacements, include rewrites, sed-style substitutions, SPDX insertion, and external xxHash handling.
- **Dependencies / role / risks / notes:** This script is central to the Linux-kernel port flow: it copies selected `lib/` sources, removes threading/unsupported paths, rewrites headers, and normalizes macros. It only handles a constrained subset of preprocessor syntax, so its correctness is heuristic rather than compiler-complete; the companion kernel tests and `macro-test.sh` exist partly to validate its output. Study `_preprocess_once()`, `_handle_if_block()`, and `go()` for the transformation pipeline.

## `sources/mold/third-party/zstd/contrib/gen_html/Makefile`
- **Purpose / configuration:** Builds `gen_html` and uses it to regenerate `../../doc/zstd_manual.html` from `../../lib/zstd.h`. Extracts version components from macros in `zstd.h` via `sed`.
- **Integration / risks / notes:** Documentation-generation helper tied directly to public header structure. ABI relevance is indirect: the generated manual reflects public API declarations and comments. Risk is fragility if header macro formatting changes.

## `sources/mold/third-party/zstd/contrib/gen_html/gen-zstd-manual.sh`
- **Purpose / configuration:** Shell wrapper around `gen_html` that extracts version numbers from `../../lib/zstd.h`, prints `ZSTD_VERSION=...`, and generates `./zstd_manual.html`.
- **Integration / risks / notes:** Simpler alternative to the Makefile target; useful for manual regeneration. Like the Makefile, it assumes stable `sed`-parsable version defines.

## `sources/mold/third-party/zstd/contrib/gen_html/gen_html.cpp`
- **Purpose / symbols:** C++ parser/generator that converts annotated comment blocks in `zstd.h` into HTML manual sections. Key helpers are `trim()`, `get_lines()`, `print_line()`, and the `main()` loop that interprets `/*!`, `/**`, `/*=`, and typedef blocks differently.
- **Dependencies / role / risks / notes:** Depends only on standard C++ IO/containers and the comment conventions embedded in `zstd.h`. Integration role is doc tooling, but it implicitly defines which source annotations are considered public manual content. Risk is parser brittleness: it is line-oriented and convention-driven, not a real C parser.

## `sources/mold/third-party/zstd/contrib/largeNbDicts/Makefile`
- **Purpose / configuration:** Builds the `largeNbDicts` benchmark by combining `largeNbDicts.c` with several object files borrowed from `../../programs` plus `xxhash.o` and `libzstd.a`.
- **Integration / risks / notes:** This is a standalone performance investigation harness, not normal product code. It depends on program-side utilities (`util.c`, `benchfn.c`, etc.), so it sits across library/program boundaries.

## `sources/mold/third-party/zstd/contrib/largeNbDicts/largeNbDicts.c`
- **Purpose / symbols:** Benchmark tool focused on compression/decompression with very many dictionaries to study cache-miss-heavy scenarios. Major areas: generic buffer/slice abstractions, dictionary collection creation/shuffling, `compressBlocks()`, timed benchmark glue using `BMK_*`, CSV output, and CLI parsing for block sizing, dictionary counts, attach/search prefs, and aggregate metric mode.
- **Dependencies / role / risks / notes:** Depends on `util.h`, `benchfn.h`, static-linking-only zstd APIs, and `zdict.h`. Integration role is experimental performance analysis around `CDict`/`DDict` behavior and advanced `ZSTD_CCtx_params`. Risks: heavy use of `assert`/`abort`, a lot of manual ownership, and some benchmark code ignores return values from compression helpers beyond coarse error checks.

## `sources/mold/third-party/zstd/contrib/linux-kernel/Makefile`
- **Purpose / configuration:** Generates a freestanding Linux-kernel-compatible zstd tree using `freestanding.py`, then copies kernel wrapper sources/headers and test Makefile pieces. Important defines/undefines disable intrinsics, legacy support, Windows/compiler-specific paths, threading, tracing, and assembly; includes are rewritten toward Linux headers and xxHash becomes external.
- **Integration / risks / notes:** This is the build recipe for the kernel port, plus `import` helpers into an external Linux tree and a `test` target that builds the generated code in user space. It is the most important consumer of `freestanding.py`. Risk: many macro assumptions must stay synchronized with upstream source conditionals, and it manually deletes `huf_decompress_amd64.S`.

## `sources/mold/third-party/zstd/contrib/linux-kernel/btrfs-benchmark.sh`
- **Purpose / configuration:** Benchmark script for measuring Btrfs compression/decompression by repeatedly copying the Silesia corpus to a mounted Btrfs filesystem, reporting approximate ratio via `df`/`du`, then timing a tar readback.
- **Integration / risks / notes:** External performance experiment, not build logic. It documents historical zstd-vs-zlib/lzo results and expected invocation style via Btrfs mount options. Risk is environment specificity: hard-coded `/dev/sda3`, `/mnt/btrfs`, `sudo`, and benchmark corpus paths.

## `sources/mold/third-party/zstd/contrib/linux-kernel/btrfs-extract-benchmark.sh`
- **Purpose / configuration:** Similar to the previous script, but benchmarks copying and extracting a Linux tarball on Btrfs, then reports compressed ratios before and after extraction and times a readback.
- **Integration / risks / notes:** Another external storage/filesystem benchmark script for evaluating zstd compression in realistic kernel/filesystem scenarios. Same portability risks: fixed device/path assumptions and dependence on privileged host setup.

## `sources/mold/third-party/zstd/contrib/linux-kernel/decompress_sources.h`
- **Purpose / symbols:** Single-translation-unit include list for decompression-only sources, intended for kernel boot/decompressor use. It defines `ZSTD_DISABLE_ASM 1` and directly includes selected `.c` files plus `zstd_decompress_module.c`.
- **Integration / risks / notes:** Critical integration artifact for kernel-side decompressor embedding; it bypasses normal compilation units to make a self-contained decompression TU. Risk is include-order fragility and hidden dependence on source files being safe to include transitively.

## `sources/mold/third-party/zstd/contrib/linux-kernel/linux.mk`
- **Purpose / configuration:** Kernel Kbuild fragment declaring object groups `zstd_compress`, `zstd_decompress`, and `zstd_common`, and mapping them to specific generated source files.
- **Integration / risks / notes:** This is the handoff point from the generated freestanding tree into Linux’s build system. ABI/tooling relevance is high because exported kernel modules depend on exactly this object partitioning. Risk is drift if generated source names or required source lists change upstream.

## `sources/mold/third-party/zstd/contrib/linux-kernel/linux_zstd.h`
- **Purpose / symbols:** Kernel-facing wrapper API for zstd because upstream symbols are not directly exported in-kernel. It typedefs many upstream types (`zstd_cctx`, `zstd_dctx`, `zstd_parameters`, `zstd_sequence`, etc.) and declares wrapper functions for single-pass, streaming, parameter selection, frame inspection, and external sequence producer registration.
- **Dependencies / role / risks / notes:** Depends on generated `<linux/zstd_lib.h>` and `<linux/zstd_errors.h>`. It is the stable-ish kernel integration contract layered over upstream zstd internals/public API. Risk is API drift: wrapper declarations must remain synchronized with the generated module implementations and upstream type semantics.

## `sources/mold/third-party/zstd/contrib/linux-kernel/mem.h`
- **Purpose / symbols:** Linux-kernel-specific replacement for zstd’s `mem.h`, mapping byte-order and unaligned-access helpers to kernel facilities. Defines zstd integer aliases, `MEM_read*`/`MEM_write*`, LE/BE helpers, and swap functions using `get_unaligned*`, `put_unaligned*`, and `swab*`.
- **Dependencies / role / risks / notes:** Depends on kernel-style headers `unaligned.h`, `compiler.h`, `swab.h`, `types.h`, and `debug.h`. It is a key portability layer for the freestanding port. Risk is platform assumption mismatch; correctness relies on the test shim headers accurately modeling kernel behavior.

## `sources/mold/third-party/zstd/contrib/linux-kernel/squashfs-benchmark.sh`
- **Purpose / configuration:** Benchmarks SquashFS creation and readback using a prepared root tree and `mksquashfs`, then reports approximate compression ratio.
- **Integration / risks / notes:** External performance script for filesystem-level evaluation of zstd options. Same caveats as the Btrfs scripts: host-specific paths, `sudo`, and benchmarking-only value.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/Makefile`
- **Purpose / configuration:** User-space test harness for the generated kernel port. Builds a static archive `liblinuxzstd.a` from the generated `../linux/lib/zstd` sources, plus `test` and `static_test`; `run-test` executes `macro-test.sh`, `test`, and `static_test`.
- **Integration / risks / notes:** This is the main regression net for `freestanding.py` output. It injects test-only include shims and disables ASan workspace poisoning. Risk is partial coverage: it validates buildability and a few smoke tests, not full kernel integration.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/compiler.h`
- **Purpose / symbols:** Minimal shim for kernel compiler annotations in tests: defines `inline`, `noinline`, and `fallthrough`.
- **Integration / risks / notes:** Lets generated freestanding code compile outside the kernel. Very small surface; risk is under-modeling actual kernel compiler macro behavior.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/errno.h`
- **Purpose / symbols:** Minimal errno shim defining `EINVAL 22`.
- **Integration / risks / notes:** Only enough for xxHash/test code paths shown here. Risk is obvious incompleteness if more errno values are needed.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/kernel.h`
- **Purpose / symbols:** Tiny kernel shim defining `WARN_ON` and alignment macros `PTR_ALIGN`, `ALIGN`, and `ALIGN_MASK`.
- **Integration / risks / notes:** Supports generated code expecting kernel helpers. Risk is semantic mismatch because `WARN_ON` is stubbed away and alignment macros assume compatible host types/extensions.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/limits.h`
- **Purpose / symbols:** Wrapper that simply includes libc `<limits.h>`.
- **Integration / risks / notes:** Exists because freestanding generation rewrites includes to kernel paths. Very low complexity; low risk.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/math64.h`
- **Purpose / symbols:** Minimal shim exposing `div_u64(dividend, divisor)` as plain division.
- **Integration / risks / notes:** Satisfies kernel-style API references for tests. Risk is only if real kernel helper semantics differ for edge cases or architectures.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/module.h`
- **Purpose / symbols:** Shim for module/export macros: `EXPORT_SYMBOL`, `EXPORT_SYMBOL_GPL`, `MODULE_LICENSE`, and `MODULE_DESCRIPTION`.
- **Integration / risks / notes:** Allows module-style source files to compile in user space by turning exports into dummy pointers. Good enough for linkage smoke tests, not for real module semantics.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/printk.h`
- **Purpose / symbols:** Stub header defining `pr_debug(...)` as no-op.
- **Integration / risks / notes:** Eliminates kernel logging dependency in user-space tests. Risk is suppressed diagnostics hiding behavior during tests.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/stddef.h`
- **Purpose / symbols:** Wrapper that includes standard `<stddef.h>`.
- **Integration / risks / notes:** Another path-rewrite compatibility shim. No substantive logic.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/swab.h`
- **Purpose / symbols:** Shim implementing `swab32` and `swab64` via compiler builtins.
- **Integration / risks / notes:** Supports endian helpers in the kernel-specific `mem.h`. Narrow and straightforward.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/types.h`
- **Purpose / symbols:** Minimal type shim including `<stddef.h>` and `<stdint.h>`.
- **Integration / risks / notes:** Supplies kernel-like integer types used by generated code and test shims. Incomplete relative to real kernel `types.h`, but enough for this harness.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/unaligned.h`
- **Purpose / symbols:** User-space implementation of kernel unaligned-access helpers, including endianness detection, swap helpers, `get_unaligned_*`, `put_unaligned_*`, and generic `get_unaligned`/`put_unaligned` macros.
- **Dependencies / role / risks / notes:** Critical test shim because kernel-port `mem.h` relies on these semantics for all low-level loads/stores. There are correctness risks: `_swap16()` masks look suspicious (`0xF`/`0xF0` instead of full-byte masks), `get_unaligned_be16`/`put_unaligned_be16` are referenced in macros but not defined in the visible file, and some swap calls ignore returned values. This header deserves close scrutiny if kernel-port tests misbehave.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/include/linux/xxhash.h`
- **Purpose / symbols:** Inlined Linux-style xxHash implementation plus declarations for 32/64-bit hashing and streaming state. Exposes `xxh32`, `xxh64`, `xxhash`, state structs, reset/update/digest/copy helpers, and embeds full implementations in the header under `XXH_API static inline`.
- **Dependencies / role / risks / notes:** Acts as the external xxHash provider expected by the generated kernel zstd port. It depends on the test shims for unaligned access, errno, and module/kernel macros. Risk is substantial because this huge header is both API and implementation; any bug in the shim layer or endian helpers directly affects zstd dictionary/hash behavior.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/macro-test.sh`
- **Purpose / configuration:** Grep-based regression script ensuring that `freestanding.py` fully removed or resolved a fixed set of macros from generated headers and sources.
- **Integration / risks / notes:** This is a sanity check on source transformation quality rather than runtime behavior. It guards against partially-resolved conditional compilation leaking into the kernel port. Risk is false positives/negatives because it is raw text search.

## `sources/mold/third-party/zstd/contrib/linux-kernel/test/static_test.c`
- **Purpose / symbols:** Smoke test that directly includes `decompress_sources.h` and exercises `zstd_init_dctx()` / `zstd_decompress_dctx()` on a hard-coded empty zstd frame using allocated workspace. `CONTROL` aborts on failure.
- **Dependencies / role / risks / notes:** Validates the single-TU decompressor embedding path used for kernel boot/decompression scenarios. It depends on the generated kernel wrapper API plus the direct inclusion bundle. Risk is narrow coverage: only empty-frame decompression is tested, but it is valuable because it probes the static inclusion model specifically.
