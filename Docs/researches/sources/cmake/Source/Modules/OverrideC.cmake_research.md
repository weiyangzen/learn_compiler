# Research: sources/cmake/Source/Modules/OverrideC.cmake

## Purpose
Applies a targeted compiler-flag workaround for GNU C on AIX by appending `-pthread` to the initial C flags.

## Important APIs/Data Structures
- Checks the combined key `"${CMAKE_SYSTEM_NAME};${CMAKE_C_COMPILER_ID}"`.
- Appends to `CMAKE_C_FLAGS_INIT`.

## Control Flow
Single conditional branch: when the host is AIX and the C compiler ID is GNU, append ` -pthread` to the initial C flags string.

## Dependencies
- Relies on `CMAKE_SYSTEM_NAME`, `CMAKE_C_COMPILER_ID`, and `CMAKE_C_FLAGS_INIT` being defined by the surrounding configure process.

## Integration Points
Loaded during compiler/platform initialization to seed the default C flag set before project-specific logic extends it.

## Risks
The behavior is intentionally narrow but global for the toolchain instance. If the platform/compiler quirk changes, this can become either unnecessary or insufficient.

## Test/Build Signals
The practical signal is successful threaded C builds on AIX with GNU. Non-AIX or non-GNU configurations should remain unaffected because the file is otherwise inert.
