# Research: sources/cmake/Tests/Cuda/ToolkitBeforeLang/CMakeLists.txt

## Purpose
This top-level build script belongs to the toolkit-discovery fixture that resolves CUDAToolkit before enabling the CUDA language and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(ToolkitBeforeLang)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `message` command (4 use(s)).
- Leans on the `if` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `find_package` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> find_package -> if -> message -> endif -> enable_language -> add_executable` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.
- References sibling file `main.cpp`.

## Integration points
- Coordinates with local fixture files such as `main.cpp`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
