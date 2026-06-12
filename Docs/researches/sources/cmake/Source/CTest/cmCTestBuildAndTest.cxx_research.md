# Research: sources/cmake/Source/CTest/cmCTestBuildAndTest.cxx

## Purpose
Implements the `ctest --build-and-test` workflow that configures a project, builds one or more targets, optionally discovers a test executable, and runs it within a single timeout budget.

## Important APIs/Data Structures
- `Run()` is the top-level orchestration method.
- `RunCMake(cmake*)` configures the project by directly invoking the embedded CMake instance.
- `RunTest(...)` spawns the test process with `cmUVProcessChain`, streams decoded output, and handles timeouts/termination.
- `cmCTestBuildAndTestCaptureRAII` temporarily redirects CMake message/stdout/stderr/progress callbacks to the console.
- Internal state includes generator/platform/toolset, build options, source/binary dirs, build targets, executable discovery hints, and the global `Timeout`.

## Control Flow
`Run()` validates that a build generator was specified, constructs a `cmake` instance, and optionally infers the configuration from `ConfigSample`. It starts a wall-clock timer covering configure, build, and test. It ensures the binary directory exists and becomes the working directory. If `BuildNoCMake` is set it loads the cache and configures only the global generator state; otherwise it runs the CMake configure step, optionally twice if `BuildTwoConfig` is enabled.

It then builds each requested target using `cmGlobalGenerator::Build`, recomputing remaining timeout before each build. If no `TestCommand` is set, it exits. Otherwise it resolves the executable path via `cmCTestTestHandler::FindExecutable`, optionally switches to `BuildRunDir`, prints the executed command, recomputes remaining timeout, and runs the test subprocess. Any configure/build/test failure returns nonzero.

## Dependencies
- Embedded CMake APIs: `cmake`, `cmGlobalGenerator`, `cmBuildArgs`, `cmBuildOptions`.
- CTest utilities: `cmCTest`, `cmCTestTestHandler`.
- Process/runtime helpers: `cmUVProcessChain`, `cmUVStream`, `cmProcessOutput`, `cmWorkingDirectory`.
- Filesystem/path utilities from `cmSystemTools`.

## Integration Points
- Consumes CTest config type and command-line/populated state via the owning `cmCTest` instance.
- Reuses CMake build command generation and target building instead of shelling out manually for build steps.
- Bridges configure/build/test output directly to the console, making it user-facing rather than dashboard XML-centric.

## Risks
- A single timeout budget spans multiple phases, so long configure/build steps can starve the test phase.
- Generator/platform/toolset handling is partly manual in `BuildNoCMake` mode and could diverge from normal configure behavior.
- Executable discovery depends on heuristic search plus optional `ExecutableDirectory`, which can fail in multi-config or unusual layout setups.

## Test/Build Signals
Strong signals are end-to-end `--build-and-test` runs across single-config and multi-config generators, `BuildNoCMake` mode, repeated-config mode, target subsets, executable-discovery edge cases, and timeout expiration during both build and test phases.
