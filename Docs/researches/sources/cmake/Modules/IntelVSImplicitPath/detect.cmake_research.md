# Research: sources/cmake/Modules/IntelVSImplicitPath/detect.cmake

## Purpose
This script searches the `LIB` environment variable for the Intel Fortran runtime import library `ifconsol.lib` and writes the first matching directory into an `output.cmake` snippet.

## Important APIs/Data Structures
- Reads `LIB` from `$ENV{LIB}`.
- Iterates path entries with `foreach(dir ${LIB})` after `file(TO_CMAKE_PATH ...)` normalization.
- Emits `list(APPEND implicit_dirs "<dir>")` into `output.cmake`.

## Control Flow
The script copies the `LIB` environment variable, iterates each path entry, normalizes path separators, checks for `ifconsol.lib`, and on the first hit writes a one-line CMake fragment and stops scanning.

## Dependencies
- Relies entirely on the process environment, especially `LIB`.
- Assumes Intel Fortran installs expose `ifconsol.lib` in one of those directories.

## Integration Points
- Consumed by the sibling `CMakeLists.txt` custom command.
- Produces a tiny generated CMake file that other detection logic can include to learn `implicit_dirs`.

## Risks
- If `LIB` is not list-separated the way CMake expects, iteration may be wrong.
- Only the first match is recorded, so multiple valid Intel runtime directories are ignored.
- Failure is silent: no output file is written unless a match is found.

## Test/Build Signals
- Success yields `output.cmake` containing `list(APPEND implicit_dirs "...")`.
- Missing output or an empty `implicit_dirs` list indicates detection did not find `ifconsol.lib`.
