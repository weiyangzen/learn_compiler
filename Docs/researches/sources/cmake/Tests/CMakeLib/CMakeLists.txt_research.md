# Research: sources/cmake/Tests/CMakeLib/CMakeLists.txt

## Purpose
Build-system manifest for the `Tests/CMakeLib` suite, defining test executables, per-test arguments, optional debugger coverage, and helper/sample subdirectories.

## Important APIs/Data Structures
- `CMakeLib_TESTS` source-file list.
- `create_test_sourcelist()` generating `CMakeLibTests.cxx`.
- Executables: `CMakeLibTests`, `testEncoding`, `testAffinity`, `testUVProcessChainHelper`, optional `runcompilecommands`, optional debugger binaries.
- Per-test argument variables such as `testCTestResourceSpec_ARGS` and `testGccDepfileReader_ARGS`.

## Control Flow
- Configures `testConfig.h`, enumerates test sources, and conditionally appends debugger/Windows-specific cases.
- Builds helper executables and the aggregated `CMakeLibTests` launcher.
- Registers one `add_test(NAME CMakeLib.<test> ...)` per source in `CMakeLib_TESTS`.
- Adds `PseudoMemcheck` as a subdirectory and, when debugger support is enabled, configures named-pipe tests for both project and script modes with generator arguments forwarded.

## Dependencies
- Links tests against `CTestLib`, `CMakeLib`, `cmsys`, and debugger-related code when enabled.
- Uses CMake generator variables and target-file generator expressions.

## Integration Points
- This is the central integration node for nearly every listed `CMakeLib` source file.
- Supplies directory arguments to data-driven tests, wires debugger sample paths, and exposes optional compile-command validation tooling.

## Risks
- The aggregated test launcher means one broken registration can hide or block multiple library tests.
- Conditional debugger and Windows branches make coverage environment-dependent.

## Test/Build Signals
- Registers many `CMakeLib.*` CTest cases from a single executable.
- Explicit helper binaries and test arguments show which source files are intended as standalone tools versus aggregated unit tests.
