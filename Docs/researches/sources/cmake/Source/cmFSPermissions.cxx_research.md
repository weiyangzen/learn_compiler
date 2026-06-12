# Research: sources/cmake/Source/cmFSPermissions.cxx

## Purpose
Implements string-to-`mode_t` conversion for named filesystem permission flags used elsewhere in CMake.

## Important APIs/Data Structures
- `cmFSPermissions::stringToModeT(std::string const& arg, mode_t& permissions)` recognizes symbolic names like `OWNER_READ`, `WORLD_EXECUTE`, `SETUID`, and `SETGID`.
- The function mutates the caller-provided `permissions` bitmask with `|=`.

## Control Flow
The implementation is a linear chain of string comparisons. On a recognized token it ORs the corresponding bit constant into `permissions` and returns `true`; otherwise it leaves the mask unchanged and returns `false`.

## Dependencies
- The bit constants are declared in `cmFSPermissions.h`.

## Integration Points
This helper is a small parsing primitive likely used by install/file commands when converting user-facing permission keywords into platform-specific mode bits.

## Risks
- The API only parses one token at a time, so callers must handle tokenization and initialization of `permissions`.
- Unknown strings fail silently except for the boolean return value; callers must propagate that error themselves.

## Test/Build Signals
Low-level unit tests should cover every accepted keyword, cumulative OR behavior, and rejection of invalid names. Build-wise the file is trivial but platform-sensitive through the header constants it uses.
