# Research: sources/cmake/Tests/QtAutogen/AutogenOriginDependsOff/CMakeLists.txt

## Purpose
Configures the `AutogenOriginDependsOff` test scope and declares build targets such as `a_mc`, `a_qt`, `b_mc`, `b_qt`, `autogenOriginDependsOff` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `a_mc` (custom_target), `a_qt` (library), `b_mc` (library), `b_qt` (library), `autogenOriginDependsOff` (executable)
- Variables set or overridden: `mocs_compilation_cpp`, `CSD`, `CBD`
- Key CMake properties/variables referenced: `CMAKE_GENERATOR`, `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_COMMAND`, `AUTOMOC`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `cmake_minimum_required`, `project`, `include`, `get_property`, `if`, `set`, `else`, `endif`.
- Conditional blocks and loops gate language-specific setup, per-config properties, or optional subtests.
- Later commands register side effects with the generated buildsystem, so observable behavior often happens at build, install, or test time rather than during configure.

## Dependencies
- Direct script/module dependencies: `include("../AutogenCoreTest.cmake")`
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.
- Integrates with sibling directories or helper modules, so behavior can span multiple configure scopes and generated files.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
