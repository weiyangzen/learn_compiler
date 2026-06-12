# Research: sources/cmake/Source/cmCTest.h

## Purpose
Declares `cmCTest`, the main runtime object representing one `ctest` invocation. The header exposes the public surface for running tests, dashboards, submissions, process helpers, logging, and configuration transfer into lower-level handlers.

## Important APIs/Data Structures
- `enum Part` names the dashboard phases from `PartStart` through `PartUpload`.
- Test model enums/constants: `UNKNOWN`, `EXPERIMENTAL`, `NIGHTLY`, `CONTINUOUS`.
- Error bitmask constants: `UPDATE_ERRORS`, `CONFIGURE_ERRORS`, `BUILD_ERRORS`, `TEST_ERRORS`, `MEMORY_ERRORS`, `COVERAGE_ERRORS`, `SUBMIT_ERRORS`.
- Logging API with `enum LogType`, `Log`, `GetColorCode`, and the `cmCTestLog`/`cmCTestOptionalLog` macros.
- Execution APIs: `Run`, `ProcessSteps`, `TestDirectory`, `RunCommand`, `RunMakeCommand`, `Initialize`.
- Configuration APIs: `GetCTestConfiguration`, `SetCTestConfiguration`, `EmptyCTestConfiguration`, `SetCMakeVariables`, `UpdateCTestConfiguration`.
- Output/submission APIs: `StartXML`, `EndXML`, `GenerateNotesFile`, `GenerateDoneFile`, `SubmitExtraFiles`, `AddSubmitFile`, `GetSubmitFiles`.
- State accessors for timeout, parallelism, load, repeat mode, no-tests mode, JSON output, failover, label/subproject summaries, instrumentation.
- PIMPL boundary: forward-declared `struct Private` and `std::unique_ptr<Private> Impl`.

## Control Flow
- The header presents `cmCTest` as the central coordinator while hiding most storage and mode logic behind the private implementation.
- Many methods expose narrow helper roles so specialized handlers can query runtime policy without owning global CTest state.
- The logging macros normalize message formatting into a common `ostringstream`-to-`Log` path.

## Dependencies
- Standard library containers, chrono/time facilities, and streams.
- CMake utility types such as `cmDuration`, `cmProcessOutput::Encoding`, `cm::optional`, and forward declarations for handler-adjacent classes.

## Integration Points
- Used by `ctest` front-end code and by handler classes that need a shared runtime context.
- Bridges configuration and reporting between CMake script execution, test execution, submission, and instrumentation layers.
- The header’s helper methods make `cmCTest` the API surface consumed by script handlers, XML writers, and command-line processors.

## Risks
- The class surface is broad; changing method contracts here can ripple through many handlers.
- Many getters expose mutable runtime policy decisions indirectly, so incorrect defaults in the private implementation can affect wide areas without header changes.
- Macro-based logging is convenient but hides call sites from some static analyses.

## Test/Build Signals
- Compilation of this header exercises a large portion of forward declarations and shared utility includes.
- Interface-level regression tests should validate enum-to-string mappings, public setter/getter consistency, and handler interactions that depend on timeouts, repeat modes, submit files, and output settings.
