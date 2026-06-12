# Research: sources/cmake/Source/CPack/WiX/cmCMakeToWixPath.cxx

## Purpose
Provides the path normalization shim used when WiX tools need Windows-style source paths, especially under Cygwin.

## Important APIs/Data Structures
- Single exported function: `std::string CMakeToWixPath(std::string const&)`.
- Under `__CYGWIN__`, uses `cygwin_conv_path` and temporary buffers to convert POSIX paths to Windows paths.
- On non-Cygwin builds, returns the input unchanged.

## Control Flow
The Cygwin implementation first queries required buffer size, allocates a buffer, performs conversion, and trims whitespace from the result. Any conversion failure falls back to the original path.

## Dependencies
Uses `cmTrimWhitespace` and, on Cygwin only, the system `cygwin_conv_path` API.

## Integration Points
Consumed by WiX generator code when emitting file `Source=` attributes and command lines. It is a platform adapter between CMake’s path conventions and WiX tool expectations.

## Risks
Fallback to the original path can mask conversion errors until WiX consumes the path later. The helper only solves Cygwin conversion; other path edge cases are handled elsewhere.

## Test/Build Signals
Build behavior is platform-dependent because the implementation changes under `__CYGWIN__`. Useful tests would be platform-specific path-conversion checks and end-to-end WiX packaging under Cygwin.
