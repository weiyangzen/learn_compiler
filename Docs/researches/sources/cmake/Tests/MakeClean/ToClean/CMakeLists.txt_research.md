# Research: sources/cmake/Tests/MakeClean/ToClean/CMakeLists.txt

## Purpose
Configures the `ToClean` test scope and declares build targets such as `toclean`, `customTarget`, `acf_exec`, `acf_lib`, `acf_custom` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Declared functions/macros: `addCleanFile` (function), `writeCleanFile` (function), `addPostBuildFile` (function), `test_target_property` (function)
- Build targets: `toclean` (executable), `customTarget` (custom_target), `acf_exec` (executable), `acf_lib` (library), `acf_custom` (custom_target)
- Variables set or overridden: `CMAKE_INTERMEDIATE_DIR_STRATEGY`, `CSD`, `CBD`, `CLEAN_FILE_CONTENT`, `DUMMY_CONTENT_FILE`, `CustomCommandFile`, `MakeDirPropFileAbs`, `MakeDirPropExpFileRel`, `MakeDirPropExpFileAbs`, `DirPropFileRel`
- Key CMake properties/variables referenced: `CMAKE_INTERMEDIATE_DIR_STRATEGY`, `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_FILES_DIRECTORY`, `CMAKE_CXX_OUTPUT_EXTENSION`, `CMAKE_COMMAND`, `CMAKE_GENERATOR`, `CMAKE_EXECUTABLE_SUFFIX`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `cmake_minimum_required`, `project`, `set`, `set_property`, `function`, `endfunction`, `file`, `add_executable`.
- Conditional blocks and loops gate language-specific setup, per-config properties, or optional subtests.
- Later commands register side effects with the generated buildsystem, so observable behavior often happens at build, install, or test time rather than during configure.

## Dependencies
- Direct script/module dependencies: `add_subdirectory(EmptySubDir)`
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.
- Integrates with sibling directories or helper modules, so behavior can span multiple configure scopes and generated files.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
