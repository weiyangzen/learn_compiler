# Research: sources/ccache/src/ccache/execute.hpp
## Purpose
Declares compiler execution and executable-discovery helpers.

## Important APIs/Data Structures
- `int execute(Context&, const char* const* argv, util::Fd&& fd_out, util::Fd&& fd_err);`
- `void execute_noreturn(const char* const* argv, const std::filesystem::path& temp_dir);`
- `std::string find_non_ccache_executable(...)`
- `std::filesystem::path find_executable_in_path(...)`

## Control Flow
- The header exposes both a capture-returning execution path and a non-returning `exec`-style path.

## Dependencies
- Depends on `util::Fd`, filesystem paths, callbacks, optional exclude paths, and a forward-declared `Context`.

## Integration Points
- Called by compile orchestration and compiler-discovery logic elsewhere in ccache.

## Risks
- The search helpers expose enough flexibility to be reused broadly, but callers must supply the right exclusion path or ccache can rediscover itself.

## Test/Build Signals
- API shape suggests process tests and path-search tests rather than complex unit logic in the header.
