# Research: sources/cmake/Modules/Squish4RunTestCase.sh

## Purpose
- Launches a Squish 4 GUI test run by stopping any stale server, registering the AUT, starting the daemon, executing the requested test case, and then shutting the server down.

## Important APIs/Data Structures
- External tools or commands referenced: `$SQUISHSERVER`, `sleep`, `$SQUISHRUNNER`.

## Control Flow
- Execution is procedural shell orchestration: start or stop the Squish server as needed, invoke the runner with the positional parameters supplied by CMake, capture the runner exit status, and exit with the same code so CTest/CMake can mark the test pass or fail.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.
- Runtime command dependencies inferred from the file: `$SQUISHSERVER`, `sleep`, `$SQUISHRUNNER`.

## Integration Points
- The file sits in the test execution path behind `FindSquish`/`squish_add_test`, bridging CTest’s CMake-script execution to external Squish server and runner binaries.

## Risks
- The script shells out to external GUI-test tooling and trusts caller-supplied paths, wrappers, and environment variables. Failures can stem from timing, stale servers, missing AUT registration, or platform-specific launcher differences rather than from CMake logic itself.

## Test/Build Signals
- The shell script forwards the Squish runner exit code, so test harnesses observe pass/fail directly from process status. Console `echo` lines provide lightweight traceability in logs.
