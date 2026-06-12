# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_cxx_and_cuda.cmake

## Purpose
This CMake fixture defines the `unitybuild_cxx_and_cuda` scenario in `UnityBuild`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, project, foreach, file, list, endforeach, add_library, set_target_properties, set_source_files_properties. Notable variables/properties: CMAKE_CUDA_ARCHITECTURES, CUDA, CXX, RANGE, CMAKE_CURRENT_BINARY_DIR, WRITE, APPEND, SHARED.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: unitybuild_cxx_and_cuda-check.cmake

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, project, foreach, file, list, endforeach, add_library, set_target_properties Local companions: unitybuild_cxx_and_cuda-check.cmake File snapshot: set(CMAKE_CUDA_ARCHITECTURES all-major) project(unitybuild_c_and_cxx CUDA CXX) set(srcs f.cu) foreach(s RANGE 1 8) set(src_cu "${CMAKE_CURRENT_BINARY_DIR}/s${s}.cu") file(WRITE "${src_cu}" " int f(int);\n int s${s}(void) { return f(${s}); }\n" ) set(src_cxx "$
