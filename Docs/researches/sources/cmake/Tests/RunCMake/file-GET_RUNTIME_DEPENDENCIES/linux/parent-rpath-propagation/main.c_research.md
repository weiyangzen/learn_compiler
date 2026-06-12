# Research: sources/cmake/Tests/RunCMake/file-GET_RUNTIME_DEPENDENCIES/linux/parent-rpath-propagation/main.c

## Purpose
Native helper program source for the `file-GET_RUNTIME_DEPENDENCIES/linux/parent-rpath-propagation` test area. It exists to give the surrounding CMake/CTest cases a predictable executable or shared-library behavior that is difficult to fake with pure script text.

## Important APIs/Data Structures
- C entry points/functions detected: main.
- No nontrivial header list detected.
- Important data shape: process exit status, stdout/stderr text, or link-time dependency edges encoded in 12 lines of C helper code.

## Control Flow
- Compiled by a sibling `CMakeLists.txt` or helper build step before the higher-level RunCMake scenario executes it.
- Control flow is intentionally small and deterministic so the surrounding test can attribute observed behavior to the CMake feature under test rather than to complex helper logic.
- The observable contract is centered on `main`, which returns or emits the values the test harness later inspects.

## Dependencies
- Depends on the host C toolchain and the build graph created by the local test project.
- May also participate in runtime-dependency, process-exit, or jobserver propagation tests depending on how sibling scripts invoke it.

## Integration Points
- Referenced by nearby CMake test projects to create a concrete binary, library, or process behavior probe.
- Its compiled artifact is not the end goal; it is instrumentation for the CMake regression case.

## Risks
- Tiny helper programs can still be platform-sensitive if they assume POSIX signals, executable naming, or linker behavior.
- Changing emitted text or exit codes breaks the paired expected-output fixtures immediately.

## Test/Build Signals
- Contains 1 detected function definition(s) and 0 include directive(s).
- Its presence indicates the surrounding test covers an end-to-end configure/build/run path rather than a parser-only script path.
