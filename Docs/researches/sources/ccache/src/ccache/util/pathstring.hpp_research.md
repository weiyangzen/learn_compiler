# Research: sources/ccache/src/ccache/util/pathstring.hpp
## Purpose
`PathString` provides a cheap bridge from `std::filesystem::path` to a `std::string`/`const char*` view suitable for C APIs, avoiding unnecessary copies on platforms where the native path type is already `char`-backed.

## Important APIs/Data Structures
The class stores either a copied `std::string` on Windows or a reference to the original path elsewhere. It exposes conversion to `const std::string&`, `str()`, and `c_str()`.

## Control Flow
Construction chooses between copy and reference depending on `_WIN32`. `str()` returns the cached string on Windows and `path.native()` on non-Windows systems.

## Dependencies
Only `<filesystem>` and `<string>` are required.

## Integration Points
This wrapper is used pervasively wherever util code passes `std::filesystem::path` into `open`, `fopen`, `unlink`, `utime`, or other C-style APIs.

## Risks
The non-Windows branch stores a reference to the original path object, so callers must not outlive that referenced path. The class is intentionally lightweight and does not own data in that branch.

## Test/Build Signals
This is a header-only portability shim. Successful compilation of file/path/temp-file modules implicitly validates it.
