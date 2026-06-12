# Research: sources/ccache/src/ccache/util/exec.hpp

## Purpose
Declares the synchronous subprocess execution helper that captures output.

## Important APIs/data structures
Exports `tl::expected<std::string, std::string> exec_to_string(const Args& args);`.

## Control flow
The signature makes success return the combined output string and failure return a diagnostic string. Shell parsing is intentionally not part of the API; callers pass an `Args` object.

## Dependencies
Depends on `util::Args`, `tl::expected`, and `std::string`.

## Integration points
This is the public seam for any caller that wants a small, blocking subprocess utility without managing pipes directly.

## Risks
Because the API is all-or-nothing and in-memory, it is a poor fit for streaming or very large outputs. Callers also need to understand that command escaping is already resolved in the `Args` object.

## Test/build signals
The narrow API suggests concise unit or integration tests around exit status and captured output are sufficient.
