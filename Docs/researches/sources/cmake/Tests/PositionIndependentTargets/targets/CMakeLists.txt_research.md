# Research: sources/cmake/Tests/PositionIndependentTargets/targets/CMakeLists.txt

## Purpose
Configures the `targets` test scope and declares build targets such as `test_target_executable_properties`, `test_target_shared_library_properties`, `test_target_static_library_properties` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `test_target_executable_properties` (executable), `test_target_shared_library_properties` (library), `test_target_static_library_properties` (library)
- Key CMake properties/variables referenced: `CMAKE_CURRENT_SOURCE_DIR`, `POSITION_INDEPENDENT_CODE`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `add_executable`, `set_target_properties`, `add_library`.

## Dependencies
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
