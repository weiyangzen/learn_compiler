# Research: sources/cmake/Modules/MatlabTestsRedirect.cmake

## Purpose
Internal test launcher script for `FindMatlab` that constructs a MATLAB command line, captures logs, and maps process failures to CMake configure errors.

## Important APIs/Data Structures
Key variables/properties: `Matlab_UNIT_TESTS_CMD`, `Matlab_SCRIPT_TO_RUN`, `Matlab_LOG_FILE`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. It shells out to host tools to inspect toolchain capabilities, SDK paths, NDK metadata, or external test runners.

## Dependencies
External/runtime dependencies: `matlab`, `MATLAB executable and test files`.

## Integration Points
It is invoked by `FindMatlab`-generated test commands during configure/test setup and feeds results back through CMake fatal errors and log messages.

## Risks
Behavior depends on host tool availability and output formats, so vendor or version changes can silently break detection logic.

## Test/Build Signals
Relies on external command exit codes and parsed stdout/stderr during configuration.
