# Research: sources/ccache/src/ccache/ccache.hpp

## Purpose
`ccache.hpp` is the public entry header for the ccache executable layer. It exposes the top-level program entry function, argv splitting helpers used by tests and orchestration code, compiler-detection helpers, and a small executable-finding callback abstraction.

## Important APIs/data structures
- `extern const char CCACHE_VERSION[]`: version string shared across cache metadata and logging.
- `using FindExecutableFunction = std::function<std::string(const Context&, const std::string&, const std::string&)>;`: callback type for compiler/executable lookup.
- `int ccache_main(int argc, const char* const* argv)`: exported main-like entrypoint.
- `struct ArgvParts`: decomposes invocation into `masquerading_as_compiler`, `config_settings`, and `compiler_and_args`.
- `ArgvParts split_argv(...)`: parser for ccache-style command lines.
- `void find_compiler(...)`: resolves the underlying compiler path into `Context::orig_args[0]`.
- `CompilerType guess_compiler(...)`: filename-based compiler-family classification.
- `bool is_ccache_executable(...)`, `bool file_path_matches_dir_prefix_or_file(...)`: utility helpers reused across the executable layer.

## Control flow
- This header contains no runtime logic beyond declarations, but it defines the contract that `ccache.cpp` implements.
- The intended call path is `main -> ccache_main -> split_argv / find_compiler / guess_compiler`.
- `ArgvParts` exists specifically to let tests and callers observe invocation decomposition before execution proceeds.

## Dependencies
- Includes `config.hpp` for `CompilerType`.
- Includes `util/args.hpp` for `util::Args`.
- Forward-declares `Context` to avoid pulling the full execution-state definition into every consumer.
- Uses standard library filesystem, functional, string, and vector types.

## Integration points
- Test code can include this header and call `split_argv` or `guess_compiler` without depending on the rest of the executable implementation details.
- The compiler modules and configuration system rely on the shared `CompilerType` enum imported through `config.hpp`.
- Any alternative frontend that wants to drive ccache programmatically would use `ccache_main` and the associated helper declarations here.

## Risks
- The header is thin, so its main risk is interface drift: if implementation behavior changes but the declarations or comments are not updated, tests or external callers can rely on stale contracts.
- `FindExecutableFunction` is string-heavy and not strongly typed, so misuse at call sites could silently swap compiler names or exclusion paths.

## Test/build signals
- The comment “Tested by unit tests” on `ArgvParts` indicates this interface is intentionally exposed for test coverage.
- Because this header declares top-level executable contracts, breakage here will ripple widely through ccache binary builds and any unit tests that target command-line parsing or compiler detection.
