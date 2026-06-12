# Research: sources/automake/t/tap-passthrough-exit.sh

## Purpose
TAP support: - non-success exit status of a test script is reported in the log file See also related test 'tap-passthrough.sh'. The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases. On the Automake side it manipulates variables/rules including `TEST_LOG_COMPILER`, `TESTS`.

## Important APIs/Data Structures
- Important Automake variables or rule knobs: `TEST_LOG_COMPILER`, `TESTS`.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- It then imports `tap-setup.sh`, so the test inherits a prebuilt TAP-oriented project skeleton before specializing the individual `.test` payloads.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- `tap-setup.sh` seeds TAP-aware test rules, expected log layout, and helper conventions for TAP driver coverage.
- Core external tools exercised here are `make`.

## Integration Points
- Automake integration points include `TEST_LOG_COMPILER`, `TESTS`, all of which steer rule expansion in the staged `Makefile.am`.
- Testsuite logging files such as `.log`, `.trs`, or `test-suite.log` are treated as integration artifacts between the TAP driver and Automake's test harness.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- TAP expectations mix parser semantics with presentation rules; changes in logging or normalization can shift pass/error classifications unexpectedly.

## Test/Build Signals
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `test $st -gt 0 || exit 1`; `grep "^ERROR: exit-$e\\.test - exited with status $e$" $log`; `run_make check TEST_LOG_DRIVER_FLAGS='--ignore-exit'`; `$FGREP ".test - exited with status" *.log && exit 1`.
