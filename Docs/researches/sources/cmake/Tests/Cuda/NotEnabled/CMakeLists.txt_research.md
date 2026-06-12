# Research: sources/cmake/Tests/Cuda/NotEnabled/CMakeLists.txt

## Purpose
This top-level build script belongs to the non-CUDA-language fixture that verifies CUDA target properties do not break pure C++ projects and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(HasCudaProps)`.
- Declares target `add_executable(CudaNotEnabled)`.
- Leans on the `set_property` command (2 use(s)).
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `add_library` command.
- Leans on the `target_compile_features` command.
- Leans on the `add_executable` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> add_library -> target_compile_features -> set_property -> add_executable -> target_link_libraries` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- References sibling file `lib.cxx`.
- References sibling file `main.cxx`.

## Integration points
- Coordinates with local fixture files such as `lib.cxx`, `main.cxx`.
- Lives under `sources/cmake/Tests/Cuda/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- The script is compact; the main risk is regression in the CMake feature it is meant to lock down.

## Test/build signals
- Its signal is whether CMake can configure the local fixture without hitting its guard conditions.
