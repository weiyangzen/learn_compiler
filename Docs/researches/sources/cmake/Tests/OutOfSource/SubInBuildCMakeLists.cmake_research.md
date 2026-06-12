# Research: sources/cmake/Tests/OutOfSource/SubInBuildCMakeLists.cmake

## Purpose
Supplies supporting CMake script logic for `sources/cmake/Tests/OutOfSource/SubInBuildCMakeLists.cmake` within the surrounding test directory.

## Important APIs/Data Structures
- Build targets: `SubInBuildCustom` (custom_target)

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `add_custom_target`.
- Later commands register side effects with the generated buildsystem, so observable behavior often happens at build, install, or test time rather than during configure.

## Dependencies
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
