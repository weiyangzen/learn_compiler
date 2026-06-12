# Research: sources/cmake/Tests/QtAutogen/AutogenTimestampDeps/CMakeLists.txt

## Purpose
Configures the `AutogenTimestampDeps` test scope and declares build targets such as `ProjectInfo`, `ext` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `ProjectInfo` (custom_target), `ext` (library)
- Variables set or overridden: `CMAKE_AUTOMOC`, `ext_lib`
- Key CMake properties/variables referenced: `CMAKE_AUTOMOC`, `CMAKE_COMMAND`, `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_BINARY_DIR`, `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_STATIC_LIBRARY_PREFIX`, `CMAKE_STATIC_LIBRARY_SUFFIX`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `cmake_minimum_required`, `project`, `include`, `set`, `add_custom_target`, `ExternalProject_Add`, `add_library`, `set_property`.
- Later commands register side effects with the generated buildsystem, so observable behavior often happens at build, install, or test time rather than during configure.

## Dependencies
- Direct script/module dependencies: `include("../AutogenCoreTest.cmake")`, `include(ExternalProject)`, `add_subdirectory(src)`
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.
- Integrates with sibling directories or helper modules, so behavior can span multiple configure scopes and generated files.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
