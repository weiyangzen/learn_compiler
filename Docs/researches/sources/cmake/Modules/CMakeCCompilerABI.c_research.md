# Research: sources/cmake/Modules/CMakeCCompilerABI.c

## Purpose
This C source is the probe program CMake compiles and inspects to extract low-level ABI facts for the C compiler, including pointer size, byte order, ABI label, and architecture id markers.

## Important APIs/Data Structures
- Includes `CMakeCompilerABI.h`, which defines the encoded `INFO:` marker objects.
- `main` references `info_sizeof_dptr`, endianness arrays, and optionally `info_abi` / `info_arch` so the linker keeps them in the binary.
- Contains a guard that errors out if a C++ compiler is incorrectly used for the C language.

## Control Flow
- Compile-time preprocessor checks validate the selected language mode.
- Runtime `main` only accumulates values from marker arrays and returns the sum; the purpose is not execution semantics but forcing those symbols into the final binary.

## Dependencies
- Direct dependency on `CMakeCompilerABI.h`.
- Built and parsed by `CMakeDetermineCompilerABI.cmake`.

## Integration Points
- Used during compiler enablement and ABI detection for C.
- The emitted binary is parsed for embedded `INFO:` strings rather than for runtime output.

## Risks
- If a compiler aggressively optimizes away marker references despite the access pattern, ABI parsing would fail.
- Wrong language front-end selection is intentionally turned into an immediate compile failure.

## Test/Build Signals
- Build success plus successful extraction of `INFO:` strings is the signal.
- Compile failure indicates either wrong compiler mode or a broken ABI-probe environment.
