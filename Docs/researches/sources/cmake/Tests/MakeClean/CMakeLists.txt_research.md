# Research: sources/cmake/Tests/MakeClean/CMakeLists.txt

## Purpose
Configures the `MakeClean` test scope and declares build targets such as `check_clean` to exercise generator or platform-specific behavior under CMake's test suite.

## Important APIs/Data Structures
- Build targets: `check_clean` (executable)
- Variables set or overridden: `CHECK_FILES`
- Key CMake properties/variables referenced: `CMAKE_COMMAND`

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `cmake_minimum_required`, `project`, `try_compile`, `if`, `message`, `else`, `endif`, `include`.
- `try_compile` branches the test on toolchain success and usually feeds diagnostics into `message()` on failure.
- Conditional blocks and loops gate language-specific setup, per-config properties, or optional subtests.
- Later commands register side effects with the generated buildsystem, so observable behavior often happens at build, install, or test time rather than during configure.

## Dependencies
- Direct script/module dependencies: `include(${MakeClean_BINARY_DIR}/ToClean/ToCleanFiles.cmake)`
- Depends on source files in the same directory tree to make the declared targets linkable or compilable.

## Integration Points
- Feeds target metadata into the generator backend; downstream test harnesses usually validate emitted compiler, linker, install-name, or autogen behavior through these targets.
- Integrates with sibling directories or helper modules, so behavior can span multiple configure scopes and generated files.

## Risks
- Failure reporting depends on nested configure/build probes, so diagnosing regressions may require inspecting generated temporary projects and captured output variables.

## Test/Build Signals
- Successful configure requires nested probe builds to compile cleanly under the requested configuration.
- Build health is signaled by whether generated targets compile/link and by any custom commands or run targets attached to them.
- The script includes explicit verification hooks or error paths that turn behavioral mismatches into configure/test failures.
