# Research: sources/cmake/Tests/PerConfig/CMakeLists.txt

## Purpose
Configures the `PerConfig` test scope and declares build targets such as `pcStatic`, `pcShared`, `perconfig` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `pcStatic` (library), `pcShared` (library), `perconfig` (executable)
- Variables set or overridden: `CMAKE_AIX_SHARED_LIBRARY_ARCHIVE`, `soname_file`, `PerConfig_COMMAND`, `PerConfig_DEPENDS`
- Key CMake properties/variables referenced: `CMAKE_AIX_SHARED_LIBRARY_ARCHIVE`, `CMAKE_COMMAND`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `project`, `set`, `add_library`, `set_property`, `if`, `endif`, `add_executable`, `target_link_libraries`.
- Conditional blocks and loops gate language-specific setup, per-config properties, or optional subtests.

## Dependencies
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
