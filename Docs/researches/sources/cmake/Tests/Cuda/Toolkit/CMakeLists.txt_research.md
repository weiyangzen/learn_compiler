# Research: sources/cmake/Tests/Cuda/Toolkit/CMakeLists.txt

## Purpose
This top-level build script belongs to the toolkit-discovery fixture that validates imported CUDA toolkit targets and variables and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(Toolkit)`.
- Declares target `add_executable(cupti)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `message` command (19 use(s)).
- Leans on the `if` command (18 use(s)).
- Leans on the `endif` command (18 use(s)).
- Leans on the `list` command (7 use(s)).
- Leans on the `foreach` command (6 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> find_package -> if -> message -> endif -> set -> foreach` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.
- References sibling file `cupti.cpp`.
- References sibling file `main.cpp`.

## Integration points
- Coordinates with local fixture files such as `cupti.cpp`, `main.cpp`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
