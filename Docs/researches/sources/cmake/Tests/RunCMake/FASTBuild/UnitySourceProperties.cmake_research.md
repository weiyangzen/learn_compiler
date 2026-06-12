# Research: sources/cmake/Tests/RunCMake/FASTBuild/UnitySourceProperties.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for FASTBuild generator features including unity builds, compiler properties, and object/shared library handling. Representative cases: Unity1, Unity2, UnityBatchSize, UnityGroup, UnityIsolate, UnityIsolateFileSet.

## Important APIs/Data Structures
- Key CMake commands: `set`, `add_executable`, `set_source_files_properties`.
- Important state variables: `CMAKE_UNITY_BUILD`.
- Embedded file/fixture references: `main.cpp`, `unity_compile_options_1.cpp`, `unity_compile_options_2.cpp`, `unity_compile_definitions_1.cpp`, `unity_compile_definitions_2.cpp`, `unity_compile_flags_1.cpp`, `unity_compile_flags_2.cpp`, `unity_include_directories_1.cpp`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `main.cpp`, `unity_compile_options_1.cpp`, `unity_compile_options_2.cpp`, `unity_compile_definitions_1.cpp`, `unity_compile_definitions_2.cpp`, `unity_compile_flags_1.cpp`, `unity_compile_flags_2.cpp`, `unity_include_directories_1.cpp`.
- Depends on suite-level command patterns such as `set`, `run_cmake`, `include`, `add_executable`, `file`, `if`.

## Integration Points
- Lives under the `FASTBuild` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (main.cpp, unity_compile_options_1.cpp, unity_compile_options_2.cpp, unity_compile_definitions_1.cpp) show which generated or source artifacts the test expects to exist.
