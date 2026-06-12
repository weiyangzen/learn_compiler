# Research: sources/cmake/Tests/QtAutogen/AutogenOriginDependsOn/CMakeLists.txt

## Purpose
Configures the `AutogenOriginDependsOn` test scope and declares build targets such as `mocDepGenFile`, `mocDepTargetUtil`, `mocDepTarget`, `SimpleLib`, `mocDepGenLib` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `mocDepGenFile` (executable), `mocDepTargetUtil` (custom_target), `mocDepTarget` (executable), `SimpleLib` (library), `mocDepGenLib` (executable)
- Variables set or overridden: `CSD`, `CBD`
- Key CMake properties/variables referenced: `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_COMMAND`, `AUTOMOC`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `cmake_minimum_required`, `project`, `include`, `include_directories`, `set`, `add_custom_command`, `add_executable`, `target_link_libraries`.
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
