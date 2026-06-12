# Research: sources/cmake/Tests/PositionIndependentTargets/global/CMakeLists.txt

## Purpose
Configures the `global` test scope and declares build targets such as `test_target_executable_global`, `test_target_shared_library_global`, `test_target_static_library_global` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `test_target_executable_global` (executable), `test_target_shared_library_global` (library), `test_target_static_library_global` (library)
- Variables set or overridden: `CMAKE_POSITION_INDEPENDENT_CODE`
- Key CMake properties/variables referenced: `CMAKE_POSITION_INDEPENDENT_CODE`, `CMAKE_CURRENT_SOURCE_DIR`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `set`, `add_executable`, `add_library`, `set_target_properties`, `file`, `check_cxx_source_compiles`, `if`, `message`.
- Conditional blocks and loops gate language-specific setup, per-config properties, or optional subtests.

## Dependencies
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.

## Risks
- Failure reporting depends on nested configure/build probes, so diagnosing regressions may require inspecting generated temporary projects and captured output variables.

## Test/Build Signals
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
- The script includes explicit verification hooks or error paths that turn behavioral mismatches into configure/test failures.
