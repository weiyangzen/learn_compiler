# Research: sources/cmake/Tests/PositionIndependentTargets/interface/CMakeLists.txt

## Purpose
Configures the `interface` test scope and declares build targets such as `piciface`, `test_empty_iface`, `sharedlib`, `test_iface_via_shared`, `objectlib` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `piciface` (library), `test_empty_iface` (executable), `sharedlib` (library), `test_iface_via_shared` (executable), `objectlib` (library), `sharedlibpic` (library), `shared_iface` (library), `test_shared_via_iface` (executable)
- Key CMake properties/variables referenced: `CMAKE_CURRENT_SOURCE_DIR`, `POSITION_INDEPENDENT_CODE`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `add_library`, `set_property`, `add_executable`, `target_link_libraries`.

## Dependencies
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.

## Risks
- Because the file is declarative, small property or variable changes can silently alter downstream generator behavior without obvious local compile errors.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
