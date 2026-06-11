## `sources/mold/third-party/zstd/lib/zstd.h`
Purpose: primary public C API for bundled zstd, spanning stable one-shot, context-based, streaming, dictionary, and large static-link-only experimental/advanced interfaces. It is both an ABI contract and a behavior/specification document for callers.

Important symbols/configuration:
- Export/deprecation macros: `ZSTDLIB_API`, `ZSTDLIB_STATIC_API`, `ZSTD_DEPRECATED`, `ZSTD_STATIC_LINKING_ONLY`.
- Versioning/constants: `ZSTD_VERSION_*`, `ZSTD_VERSION_STRING`, `ZSTD_CLEVEL_DEFAULT`, magic numbers, `ZSTD_BLOCKSIZE_MAX`.
- Stable entry points: `ZSTD_compress()`, `ZSTD_decompress()`, `ZSTD_*Ctx` lifecycle and one-shot APIs, streaming APIs, dictionary APIs, error helpers.
- Sticky parameter model: `ZSTD_CCtx_setParameter()`, `ZSTD_DCtx_setParameter()`, `ZSTD_CCtx_reset()`, `ZSTD_DCtx_reset()`.
- Large enum surfaces: `ZSTD_cParameter`, `ZSTD_dParameter`, `ZSTD_strategy`, `ZSTD_ResetDirective`, plus experimental aliases mapped onto placeholder enum values.
- Static-only area exposes ABI-sensitive internals: frame header parsing, memory estimation, static workspace init, thread-pool hookup, sequence producer API, legacy/buffer-less/block APIs, experimental params.

Dependencies:
- Standard: `<stddef.h>`, and `<limits.h>` for static-link-only bounds.
- Internal: `zstd_errors.h` for `ZSTD_ErrorCode`.
- C++ compatibility via `extern "C"`.

Integration role:
- Everything embedding zstd in `mold` depends on this header for compile-time API/ABI shape.
- The header separates stable dynamic-linkable API from unstable static-only API; this matters for third-party consumers and packaging choices.
- It also documents behavioral contracts used by CLI/program code: frame size discovery, streaming state transitions, dictionary lifetime rules, MT parameter constraints.

Risks:
- Very large API surface with many deprecated and experimental entry points increases misuse risk.
- Experimental params are intentionally unstable; enum numeric values above stable ranges should not be persisted or relied on.
- Many APIs have strict lifetime/state preconditions: referenced dictionaries/prefixes must outlive use; contexts after certain errors are undefined until reset.
- Security-sensitive knobs exist but are opt-in or mode-specific: untrusted decompressed size, large windows, raw prefix/dictionary handling, checksum skipping, stable buffer flags.
- ABI consumers must respect static vs dynamic linking boundary; using static-only declarations against shared lib builds is explicitly unsafe.

Study notes:
- Read in layers: stable simple API, explicit contexts, advanced sticky params, streaming, dictionaries, then static-only/experimental section.
- The compression model revolves around `CCtx` parameterization; `compressCCtx()` intentionally ignores advanced sticky params while `compress2()` honors them.
- Decompression has a similar split, but streaming/window limits matter more for memory defense.
- Sequence-producer and sequence-compression APIs are specialized extension points with explicit correctness requirements and notable current limitations.

## `sources/mold/third-party/zstd/lib/zstd_errors.h`
Purpose: declares zstd error-code enum and the minimal error-string API shared by the main header.

Important symbols/configuration:
- Visibility/export macros parallel `zstd.h`: `ZSTDERRORLIB_API`, `ZSTDERRORLIB_VISIBLE`.
- `ZSTD_ErrorCode` enumerates stable low-numbered codes and explicitly marks higher values as unstable.
- `ZSTD_getErrorString()` converts enum codes to text.

Dependencies:
- No standard includes; standalone aside from C/C++ linkage handling.
- Consumed by `zstd.h` and any code that wants symbolic error comparison.

Integration role:
- Defines the canonical symbolic error namespace used by `ZSTD_getErrorCode()` in `zstd.h`.
- Helps keep error handling ABI-stable enough for callers comparing known failures.

Risks:
- Comments explicitly warn that numeric values before v1.3.1 were not pinned; even now, only values `< 100` are considered stable.
- Header says this API should be used with static linking only; consumers depending on numeric stability across arbitrary shared-library versions are exposed.
- `ZSTD_error_maxCode` is sentinel-like and must not be treated as fixed.

Study notes:
- Prefer symbolic enum comparisons, not hard-coded integers.
- Stable categories cover format/header issues, corruption, dictionary failures, parameter misuse, workspace/memory problems, and progress/buffer exhaustion.
- Higher codes reveal newer/advanced features in the bundled zstd version, e.g. external sequence producer failures.

## `sources/mold/third-party/zstd/programs/Makefile`
Purpose: build script for zstd CLI variants and install/manpage flows; it wires bundled library sources into multiple executable configurations.

Important symbols/configuration:
- Includes `../lib/libzstd.mk`, so source lists and common flags come from library-side make metadata.
- Source grouping variables: `ZSTDLIB_COMMON_SRC`, `ZSTDLIB_COMPRESS_SRC`, `ZSTDLIB_DECOMPRESS_SRC`, `ZDICT_SRC`, `ZSTDLEGACY_SRC`.
- Reproducibility: most source lists are `$(sort ...)`.
- Feature autodetection via compile probes: pthread, zlib, lzma, lz4.
- Per-feature CPP/LD flags: `THREAD_CPP`, `ZLIBCPP`, `LZMACPP`, `LZ4CPP`, corresponding link flags.
- Variant targets toggle compile-time feature macros: `ZSTD_LEGACY_SUPPORT`, `ZSTD_NOBENCH`, `ZSTD_NODICT`, `ZSTD_NOCOMPRESS`, `ZSTD_NODECOMPRESS`, `ZSTD_NOTRACE`.
- Cached object-dir build path uses `BUILD_DIR=obj/$(HASH_DIR)` with dependency generation via `.d` files.

Dependencies:
- GNU make features, shell tools, compiler, linker, optional libs (`pthread`, `zlib`, `liblzma`, `liblz4`), `ronn` for manpages, platform install utilities.
- Windows resource compilation path via `windres`.

Integration role:
- Defines how the vendored zstd CLI is built within the repository, including reduced-function binaries and PGO flow.
- Encodes platform support, installation layout, and compile-time capability negotiation that affect shipped program behavior.

Risks:
- Feature detection shells out and compiles temp probes; cross-compilation or unusual toolchains may mis-detect capabilities.
- Variant macros materially change code paths and available commands/features; debugging runtime differences requires matching build target.
- `zstd-dll` narrows local source list and links against shared `libzstd`; that shifts ABI dependency from in-tree objects to external library versioning.
- `clean` removes `obj/*` recursively and temp/profile artifacts; safe here, but broad.

Study notes:
- The default `zstd` target is two-phase: first computes a cache dir, then links from `BUILD_DIR`, then conditionally copies the finished binary if content hash differs.
- `zstd-small`, `zstd-compress`, and `zstd-decompress` are useful to understand how CLI functionality is compiled out through preprocessor defines.
- Install/uninstall logic is only enabled for a platform whitelist and creates alias symlinks (`zstdcat`, `unzstd`, `zstdmt`).

## `sources/mold/third-party/zstd/programs/benchfn.c`
Purpose: generic benchmarking helper implementation for timing arbitrary functions over one or more blocks, with optional initialization, per-block result capture, and timed repeated runs.

Important symbols/configuration:
- Core API implementations: `BMK_benchFunction()`, `BMK_benchTimedFn()`, lifecycle for `BMK_timedFnState_t`.
- Internal state fields track total time budget, per-run budget, best observed run, adaptive loop count, and a stored `coolTime` timestamp.
- Error/result helpers use opaque tagged union style through `BMK_runOutcome_t`.
- Debug-only reporting macros and `CONTROL()` abort on invariant violations.

Dependencies:
- Standard: `<stdlib.h>`, `<string.h>`, `<assert.h>`.
- Internal: `timefn.h` for timing primitives and `benchfn.h` for types/prototypes.

Integration role:
- Shared utility for zstd program benchmarking/CLI measurement code; it abstracts the timing policy away from codec-specific logic.
- Designed for functions with zstd-like signatures `(src, srcSize, dst, dstCapacity, payload)` and error-check callbacks.

Risks:
- `BMK_extract_runTime()` and `BMK_extract_errorResult()` abort if called on the wrong outcome kind.
- First benchmark loop is special: only loop 0 populates `blockResults`, validates errors, and accumulates `dstSize`; later loops are timing-only.
- `BMK_benchFunction()` zero-fills destination buffers before timing, which may affect cache behavior but appears intentional for warmup/erase.
- `BMK_benchTimedFn()` adapts `nbLoops` heuristically; extremely fast or unstable workloads may produce noisy step changes.
- `coolTime` is initialized/reset but unused in this visible file, suggesting external use or dead state.

Study notes:
- Success/failure is encoded by `error_tag_never_ever_use_directly`; callers are expected to treat the struct as opaque.
- Timed mode seeks roughly `run_ms`-sized measurements but only reports runs above half the run budget to avoid timer-resolution distortion.
- `sumOfReturn` is based on the first loop only; it is a workload result summary, not a cumulative total across `nbLoops`.

## `sources/mold/third-party/zstd/programs/benchfn.h`
Purpose: public interface for the generic benchmarking helper used by zstd program code.

Important symbols/configuration:
- Result types: `BMK_runTime_t`, `BMK_runOutcome_t`.
- Callback typedefs: `BMK_benchFn_t`, `BMK_initFn_t`, `BMK_errorFn_t`.
- Parameter bundle: `BMK_benchParams_t`, carrying block arrays, capacities, optional init/error hooks, and optional `blockResults`.
- Timed benchmarking API: opaque `BMK_timedFnState_t`, creation/reset/free, completion check.
- Static allocation support: `BMK_TIMEDFNSTATE_SIZE`, `BMK_timedFnState_shell`, `BMK_initStatic_timedFnState()`.

Dependencies:
- Only `<stddef.h>`.

Integration role:
- Lets other CLI/benchmark code benchmark arbitrary block-processing functions without knowing internal timing/state layout.
- The shell union provides ABI-like size/alignment reservation for stack/static allocation while hiding the real struct definition in the `.c`.

Risks:
- Opaque-type contract is strict: direct field access is forbidden even though the layout is exposed for stack allocation.
- `BMK_TIMEDFNSTATE_SIZE` is a fixed compile-time contract with the `.c` static-assert check; mismatches would break compilation if the private struct grows too large.
- `dstBuffers`/`dstCapacities` are mandatory even if the benchmarked function ignores them.

Study notes:
- This interface is intentionally generic, but the callback shape matches compression/decompression-style functions well.
- Error handling is delegated to caller-provided `errorFn`, keeping the benchmark framework codec-agnostic.
- Static state allocation is a noteworthy portability pattern: public header publishes only a sufficiently aligned storage shell, while private code validates actual size/alignment at runtime.
