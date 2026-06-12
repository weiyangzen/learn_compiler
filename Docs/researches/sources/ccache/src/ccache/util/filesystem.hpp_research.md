# Research: sources/ccache/src/ccache/util/filesystem.hpp
## Purpose
This header wraps selected `std::filesystem` calls in `tl::expected`-returning helpers so callers can use error-code-based control flow instead of exceptions.

## Important APIs/Data Structures
It aliases `directory_iterator` and `path`, then declares macro-generated wrappers for `canonical`, `create_directories`, `create_hard_link`, `exists`, `remove`, `temp_directory_path`, and related operations. The custom `rename` declaration exists because standard behavior is not reliable on MinGW/Windows.

## Control Flow
Each macro-generated wrapper calls the corresponding `std::filesystem` function with a `std::error_code` out parameter, then returns either the result or `tl::unexpected(ec)`. Predicate wrappers collapse errors to `false`.

## Dependencies
The header depends on `tl::expected`, `std::filesystem`, and `std::error_code`. It does not depend on higher-level util modules.

## Integration Points
This wrapper is used by file utilities, lock utilities, and temp-file code to keep filesystem failures explicit and non-throwing. It standardizes error handling across the util layer.

## Risks
Predicate wrappers intentionally erase the distinction between “false” and “filesystem call failed”, which is convenient but can hide root causes when callers need diagnostics. The macro layer also makes debugger navigation slightly less direct.

## Test/Build Signals
Compilation depends on C++17 filesystem support and `tl::expected`. The comments and custom `rename` hook signal active cross-platform bug workarounds rather than a thin pass-through layer.
