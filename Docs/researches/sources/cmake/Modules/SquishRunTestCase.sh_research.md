# Research: sources/cmake/Modules/SquishRunTestCase.sh

## Purpose
- Launches a Squish GUI test run for newer Squish versions by starting the server, invoking the runner with the requested wrapper and AUT, and propagating the test exit status.

## Important APIs/Data Structures
- External tools or commands referenced: `$1`, `$2`.

## Control Flow
- Execution is procedural shell orchestration: start or stop the Squish server as needed, invoke the runner with the positional parameters supplied by CMake, capture the runner exit status, and exit with the same code so CTest/CMake can mark the test pass or fail.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.
- Runtime command dependencies inferred from the file: `$1`, `$2`.

## Integration Points
- The file sits in the test execution path behind `FindSquish`/`squish_add_test`, bridging CTest’s CMake-script execution to external Squish server and runner binaries.

## Risks
- The script shells out to external GUI-test tooling and trusts caller-supplied paths, wrappers, and environment variables. Failures can stem from timing, stale servers, missing AUT registration, or platform-specific launcher differences rather than from CMake logic itself.

## Test/Build Signals
- The shell script forwards the Squish runner exit code, so test harnesses observe pass/fail directly from process status. Console `echo` lines provide lightweight traceability in logs.
