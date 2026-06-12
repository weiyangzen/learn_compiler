# Research: sources/cmake/Modules/Internal/CMakeInspectFortranLinker.cmake

## Purpose
This module saves the discovered Fortran compiler/linker configuration into the generated platform-info file.

## Important APIs/Data Structures
- `configure_file` from `CMakeFortranCompiler.cmake.in` to `CMakeFortranCompiler.cmake`.

## Control Flow
The file simply expands the Fortran compiler template with currently known variables.

## Dependencies
- Depends on earlier Fortran compiler/linker detection and the corresponding template file.

## Integration Points
- Used during persistence of language enablement results.

## Risks
- No direct guards for incomplete upstream detection.

## Test/Build Signals
- Success writes `CMakeFortranCompiler.cmake` in the platform info directory.
