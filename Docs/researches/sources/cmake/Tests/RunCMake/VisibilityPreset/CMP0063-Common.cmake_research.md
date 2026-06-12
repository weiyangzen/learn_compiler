# Research: sources/cmake/Tests/RunCMake/VisibilityPreset/CMP0063-Common.cmake

## Purpose
This CMake fixture defines the `CMP0063-Common` scenario in `VisibilityPreset`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, add_executable, add_library. Notable variables/properties: CMAKE_VISIBILITY_INLINES_HIDDEN, CMAKE_CXX_VISIBILITY_PRESET, STATIC, SHARED, MODULE, OBJECT.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: lib.cpp Nearest harness: `sources/cmake/Tests/RunCMake/VisibilityPreset/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, add_executable, add_library Local companions: lib.cpp File snapshot: set(CMAKE_VISIBILITY_INLINES_HIDDEN 1) set(CMAKE_CXX_VISIBILITY_PRESET hidden) add_executable(myexe lib.cpp) add_library(mystatic STATIC lib.cpp) add_library(myshared SHARED lib.cpp) add_library(mymodule MODULE lib.cpp) add_library(myobject OBJECT lib.cpp)
