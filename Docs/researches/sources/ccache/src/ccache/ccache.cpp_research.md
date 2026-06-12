# Research: sources/ccache/src/ccache/ccache.cpp

## Purpose
`ccache.cpp` is the main orchestration unit for ccache's compilation-wrapping path. It parses invocation shape, resolves the real compiler, initializes `Context`, computes cache keys for direct and preprocessor modes, retrieves cached results when possible, falls back to running the compiler when necessary, and persists fresh results and manifest updates. It also centralizes policy for compiler-specific behavior, diagnostics rewriting, manifest safety, and runtime statistics.

## Important APIs/data structures
- `ccache_main(int argc, const char* const* argv)`: top-level entry that dispatches to main-option handling or compilation caching mode.
- `ArgvParts`, `split_argv(...)`: invocation splitter that distinguishes embedded config assignments from compiler arguments and detects whether ccache is masquerading as the compiler.
- `find_compiler(...)`, `guess_compiler(...)`, `is_ccache_executable(...)`: compiler resolution and recursion prevention helpers.
- `Context`: mutable execution state carrying parsed args, config, manifest, storage, temporary-file tracking, and hash/debug state.
- `Failure`: local error carrier that wraps `core::StatisticsCounters` and an optional exit code for fall-through behavior.
- `Hash`, `Hash::Digest`: cache-key builders used for common, direct-mode, preprocessor-mode, dependency-mode, and result-key hashing.
- `core::CacheEntry`, `core::Manifest`, `core::result::{Serializer,Deserializer}`, `core::ResultRetriever`: cache serialization and extraction primitives used when reading or writing cache data.
- `storage::Storage`: unified access to local and remote cache backends.
- Compiler-specific helpers from `compiler/clang.cpp` and `compiler/msvc.cpp`: CUDA chunk splitting and `/showIncludes` parsing/stripping.

## Control flow
- `ccache_main` first checks whether the executable name looks like `ccache`. If invoked with option-like first arguments it routes to `core::process_main_options`; otherwise it enters `cache_compilation`.
- `cache_compilation` calls `split_argv`, creates `Context`, reads config through `Context::initialize`, installs `SignalHandler`, logs startup state, and calls `do_cache_compilation`.
- `do_cache_compilation` performs early guards: disabled cache, missing CWD, unsupported environment variables, depend-mode downgrades, remote-storage incompatibilities with file clone/hard-link modes, and explicit `ccache:disable` token scanning in the source file.
- Hashing starts with `hash_common_info` and `hash_native_args`, then branches into direct mode and preprocessor mode:
  - direct mode computes a manifest key and may obtain a result key via `get_result_key_from_manifest`;
  - preprocessor mode runs the compiler in preprocessing mode via `get_result_key_from_cpp`, tracks included files, and validates manifest-derived keys against actual preprocessed output.
- `from_cache` retrieves a serialized result cache entry, verifies checksum and type, and uses `core::ResultRetriever` to materialize outputs.
- Cache misses continue into `to_cache`, which runs the real compiler via `do_execute`, merges preprocessor stderr, rewrites compiler stdout as needed, validates output files, writes the result to storage, and optionally updates the manifest.
- On recoverable failure, `cache_compilation` records counters, strips internal `--ccache-` arguments, restores umask as needed, and `execute_noreturn`s the original compiler command.
- Finalization always runs through `finalize_at_exit`, which logs result statistics, writes stats logs, finalizes storage, and dumps debug logs if enabled.

## Dependencies
- Internal parsing and orchestration: `argprocessing.hpp`, `argsinfo.hpp`, `execute.hpp`, `depfile.hpp`, `signalhandler.hpp`.
- Cache/data plane: `core/cacheentry.hpp`, `core/manifest.hpp`, `core/result.hpp`, `core/resultretriever.hpp`, `storage/storage.hpp`.
- Compiler-specific logic: `compiler/clang.hpp`, `compiler/msvc.hpp`, `compopt.hpp`.
- Utility layer: filesystem, logging, hashing, temporary files, process execution, tokenization, environment access, byte/string conversion, and time utilities.
- Platform-specific logic is scattered throughout for symlink following, Xcode shim resolution, Windows binary mode, Visual Studio environment handling, and MSVC output semantics.

## Integration points
- Calls `Context::initialize`, so config-loading and logging policy from `config.cpp` and `context.cpp` determine most runtime behavior.
- Uses `process_args(ctx)` from `argprocessing` to populate `ctx.args_info`, making this file the consumer rather than owner of compiler-argument normalization.
- Reads and writes cache entries through `storage::Storage` using `core::CacheEntry` format and `core::Manifest` lookup/update semantics.
- Uses `core::common` console helpers for ANSI stripping and absolute-path rewriting before emitting compiler output.
- Integrates with dependency-file logic, result serialization, remote/local stats, and compiler-check hashing, so changes here affect both cache correctness and user-visible fallback behavior.

## Risks
- Cache correctness depends on comprehensive hashing. Missed environment variables, argument classes, or compiler-specific outputs can create false hits or excessive misses.
- Direct-mode safety is subtle. The code removes manifests when manifest hits diverge from preprocessor-mode hashes, which limits corruption but also drops accumulated manifest state.
- Compiler identification is partly name-based and platform-specific; wrappers, hard links, or shim compilers can still be misclassified.
- CUDA and MSVC paths rely on ad hoc output parsing. Format drift in compiler output can silently reduce cacheability or produce invalid dependency extraction.
- The fallback path mutates argument vectors and exec state late in execution; mistakes there could invoke the wrong compiler or preserve ccache-only flags.

## Test/build signals
- The file explicitly marks `ArgvParts`/`split_argv` as unit-tested and contains many branches structured around specific compiler families, indicating broad test expectations elsewhere.
- `guess_compiler`, `find_compiler`, `file_path_matches_dir_prefix_or_file`, and manifest/direct-mode safety logic are good candidates for focused regression coverage because they are pure or near-pure decision logic.
- Build integration is indirect: this file is a core translation unit of the ccache framework/binary and depends on most subsystems compiling cleanly together.
