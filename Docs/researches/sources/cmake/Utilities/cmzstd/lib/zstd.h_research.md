# Research: sources/cmake/Utilities/cmzstd/lib/zstd.h

## Purpose

This header is the public C API contract for the vendored Zstandard library inside CMake's source tree. It defines the stable one-shot, context-based, streaming, dictionary, memory-accounting, and large experimental/static-link-only interfaces that CMake or bundled third-party code can compile against without needing private implementation headers.

## Important APIs/Data Structures

- Stable entry points start with one-shot helpers such as `ZSTD_compress`, `ZSTD_decompress`, `ZSTD_getFrameContentSize`, `ZSTD_findFrameCompressedSize`, `ZSTD_compressBound`, `ZSTD_isError`, `ZSTD_getErrorCode`, and `ZSTD_getErrorName`.
- Reusable opaque context types are declared as `ZSTD_CCtx`, `ZSTD_DCtx`, `ZSTD_CStream`, `ZSTD_DStream`, `ZSTD_CDict`, and `ZSTD_DDict`, with create/free pairs and dedicated compress/decompress functions.
- Advanced configuration is organized around enums and structs such as `ZSTD_strategy`, `ZSTD_cParameter`, `ZSTD_dParameter`, `ZSTD_ResetDirective`, `ZSTD_bounds`, `ZSTD_inBuffer`, and `ZSTD_outBuffer`.
- Dictionary and parameterized compression rely on `ZSTD_CCtx_setParameter`, `ZSTD_CCtx_setPledgedSrcSize`, `ZSTD_CCtx_reset`, `ZSTD_compress2`, `ZSTD_DCtx_setParameter`, and the dictionary/prefix loaders and reference setters.
- The static-link-only section exposes additional wire-format and tuning structures including `ZSTD_compressionParameters`, `ZSTD_frameParameters`, `ZSTD_parameters`, `ZSTD_FrameHeader`, `ZSTD_Sequence`, `ZSTD_CCtx_params`, `ZSTD_customMem`, and `ZSTD_threadPool`.
- Compile-time feature macros are part of the ABI surface: version macros, frame magic constants, buffer limits, parameter bounds, symbol visibility macros, deprecation annotations, and `ZSTD_STATIC_LINKING_ONLY`.

## Control Flow

- The file documents a layered usage model: simple one-shot compression/decompression, then explicit reusable contexts, then sticky advanced parameters, then streaming loops, then dictionary reuse, and finally experimental/static-link-only controls.
- Streaming compression expects a caller loop around `ZSTD_compressStream2` using `ZSTD_e_continue`, `ZSTD_e_flush`, or `ZSTD_e_end`, with `input.pos` and `output.pos` updated incrementally until the function returns `0` for full flush/frame completion.
- Streaming decompression similarly loops on `ZSTD_decompressStream` until it returns `0`, with positive values meaning more input or flushing is still required.
- Context reset is explicit and important: after many documented error cases, the header warns that stream/context state may be undefined and must be reset or recreated before reuse.
- Experimental APIs are conditionally compiled only when `ZSTD_STATIC_LINKING_ONLY` is defined, so build-time preprocessor flow controls whether a consumer can even name those declarations.

## Dependencies

- Direct C dependencies are `stddef.h` for `size_t`, `limits.h` for some static-only bounds, and the sibling header `zstd_errors.h` for `ZSTD_ErrorCode`.
- The file is C/C++ dual-use via `extern "C"` guards and compiler-specific visibility/deprecation attributes.
- Many declarations depend on compile-time macros such as `ZSTD_DLL_EXPORT`, `ZSTD_DLL_IMPORT`, `ZSTD_DISABLE_DEPRECATE_WARNINGS`, `ZSTD_STATIC_LINKING_ONLY`, and `ZSTD_MULTITHREAD`.

## Integration Points

- Any consumer using the vendored zstd library integrates through this header's opaque-handle API rather than internal structs.
- The error path integrates directly with `sources/cmake/Utilities/cmzstd/lib/zstd_errors.h` through `ZSTD_ErrorCode` and stringification helpers.
- CMake's build integrates this as a bundled third-party dependency, so downstream code can compile against a fixed zstd API version (`1.5.7` in this header) even if the host system lacks zstd.
- The header is also a compatibility layer across toolchains through its visibility, deprecation, and C/C++ guards.

## Risks

- The API surface is very large and split between stable and experimental sections; misuse of `ZSTD_STATIC_LINKING_ONLY` can couple callers to unstable declarations.
- Several functions document undefined or invalid reuse after errors unless the caller resets the context; ignoring that contract is a correctness risk.
- Reference-based dictionary and prefix APIs require external lifetime management. If the referenced memory is freed or mutated too early, compression/decompression correctness is at risk.
- Streaming APIs are stateful and return partial-progress hints rather than "done/not done" booleans, so incorrect loop handling can truncate frames or leave buffers partially flushed.
- Some settings only work in multithreaded builds, some are ignored or error in single-threaded builds, and some old APIs are explicitly deprecated, so build configuration changes can alter runtime behavior.

## Test/Build Signals

- The header carries strong build signals through feature gates rather than executable tests: symbol visibility macros, DLL import/export paths, `extern "C"` compatibility, and deprecation attributes are all meant to compile cleanly across compilers.
- Version macros (`ZSTD_VERSION_*`) and constants like `ZSTD_WINDOWLOG_LIMIT_DEFAULT` provide a compile-time fingerprint for the vendored zstd snapshot.
- The file explicitly separates stable ABI from static-only experimental ABI, which is a build-system signal that dynamic consumers should avoid the latter.
- There are no self-tests in the file itself; confidence comes from successful compilation of this declaration surface together with the matching zstd implementation and consumers.
