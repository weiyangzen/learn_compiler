# Research: sources/cmake/Source/ctest.cxx

## Purpose
`ctest.cxx` is the main executable entrypoint for the `ctest` program. It bootstraps argument encoding, initializes runtime support, provides early dispatch for specialized launch/instrumentation modes, exposes structured documentation for CLI help, and finally hands normal execution to `cmCTest`.

## Important APIs/Data Structures
- `cmDocumentationEntry` arrays describe the `ctest` CLI name, usage, and extensive option list.
- `main(int argc, char const* const* argv)`: sole executable entrypoint.
- `cmsys::Encoding::CommandLineArguments::Main`: normalizes command-line encoding, especially on Windows.
- `cmCTestLaunch::Main`: handles `--launch` and `--instrument` fast paths.
- `cmInstrumentation`: supports build daemon startup and timing-data collection modes.
- `cmDocumentation`: detects documentation requests and prints help/manpage-style output.
- `cmCTest{}.Run(args)`: primary handoff for standard test-driver execution.

## Control Flow
- Construct a console object and canonicalize command-line arguments through the encoding layer.
- Initialize libuv support and locate CMake resources relative to the executable.
- Short-circuit into dedicated paths for:
- `--launch`;
- `--instrument`;
- `--start-instrumentation`;
- `--wait-and-collect-instrumentation`;
- `--collect-instrumentation`.
- Validate that a logical working directory exists.
- Detect whether `CTestTestfile.cmake` or `DartTestfile.txt` exists in the working directory.
- If arguments request documentation, or no test file exists, populate `cmDocumentation` with standard sections plus the local option table and print the requested docs.
- Otherwise copy argv into a `std::vector<std::string>` and call `cmCTest::Run`.

## Dependencies
- Core runtime utilities: `cmSystemTools`, `cmStdIoConsole`.
- Documentation stack: `cmDocumentation`, `cmDocumentationEntry`.
- Test engine: `cmCTest`.
- Instrumentation-specific classes: `cmInstrumentation`, `cmInstrumentationQuery`, `CTest/cmCTestLaunch.h`.
- `cmsys/Encoding.hxx` for cross-platform argv normalization.

## Integration Points
- Serves as the front door for all `ctest` command-line usage.
- Delegates nearly all real test execution semantics to `cmCTest`, so it is tightly coupled to that class’s argument parser and execution engine.
- Integrates with instrumentation workflows that can run during or after builds and with `ctest --launch` wrappers used by generated build/test rules.
- Uses on-disk test metadata files in the current working directory to decide whether plain invocation should run tests or show help/error output.

## Risks
- The file duplicates a large user-facing option catalog; drift between this list and `cmCTest`’s actual parser would produce misleading help output.
- Early-dispatch modes bypass the normal `cmCTest` path, so they need separate validation and can regress independently.
- Behavior depends on working-directory state; missing or misdetected test files change UX between “run tests” and “print documentation/error”.

## Test/Build Signals
- Successful build proves the executable still links together documentation, instrumentation, launch, and test-engine subsystems.
- CLI smoke tests for `--help`, `--launch`, `--instrument`, and no-argument invocation in directories with and without `CTestTestfile.cmake` are the most direct signals.
- Because this file is mostly orchestration, failures usually appear as process-exit behavior mismatches rather than subtle data corruption.
