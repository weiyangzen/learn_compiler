# Research: sources/cmake/Utilities/cmlibuv/include/uv/version.h

## Purpose
`uv/version.h` publishes the vendored libuv version constants and the encoded hexadecimal version number.

## Important APIs/Data Structures
- Defines `UV_VERSION_MAJOR 1`, `UV_VERSION_MINOR 52`, `UV_VERSION_PATCH 0`.
- Defines `UV_VERSION_IS_RELEASE 1` and an empty `UV_VERSION_SUFFIX`.
- Defines `UV_VERSION_HEX` by packing major, minor, and patch into a single integer.

## Control Flow
- There is no runtime logic; this is purely a compile-time version contract.
- The surrounding comment states the compatibility rule: same major means ABI stable, while minor releases may add backward-compatible API.

## Dependencies
- No includes; completely self-contained.

## Integration Points
- `uv.h` includes this header and exposes runtime helpers `uv_version()` and `uv_version_string()` that should agree with these constants.
- Build systems and consumers may use `UV_VERSION_HEX` for feature gating.

## Risks
- The version macros must stay synchronized with the actual vendored source set; otherwise callers can compile against a misleading feature level.
- ABI expectations in comments create maintenance obligations when updating the vendored libuv snapshot.

## Test/Build Signals
- A basic version-consistency check should compare these macros with the runtime `uv_version()` result.
- Because the file is tiny, the main signal is correct synchronization during vendor updates.
