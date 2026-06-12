# Research: sources/cmake/Tests/ObjectLibrary/B/CMakeLists.txt

## Purpose
Configures the `ObjectLibraryB` test scope and declares build targets such as `B`, `Bexport` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `B` (library), `Bexport` (library)
- Variables set or overridden: `CMAKE_POSITION_INDEPENDENT_CODE`
- Key CMake properties/variables referenced: `CMAKE_POSITION_INDEPENDENT_CODE`, `CMAKE_CURRENT_SOURCE_DIR`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `project`, `set`, `add_library`, `target_include_directories`, `target_compile_definitions`, `set_property`.

## Dependencies
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
