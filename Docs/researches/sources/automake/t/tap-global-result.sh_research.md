# Research: sources/automake/t/tap-global-result.sh

## Purpose
TAP support: - which global test result derives from different test results mixed in a single script? The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases. On the Automake side it manipulates variables/rules including `TESTS`.

## Important APIs/Data Structures
- Local shell helpers: `have_rst_section()`.
- Important Automake variables or rule knobs: `TESTS`.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- It then imports `tap-setup.sh`, so the test inherits a prebuilt TAP-oriented project skeleton before specializing the individual `.test` payloads.
- Local helper functions (`have_rst_section`) encapsulate repeated assertions or fixture generation before the main scenario executes.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- `tap-setup.sh` seeds TAP-aware test rules, expected log layout, and helper conventions for TAP driver coverage.

## Integration Points
- Automake integration points include `TESTS`, all of which steer rule expansion in the staged `Makefile.am`.
- Testsuite logging files such as `.log`, `.trs`, or `test-suite.log` are treated as integration artifacts between the TAP driver and Automake's test harness.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- TAP expectations mix parser semantics with presentation rules; changes in logging or normalization can shift pass/error classifications unexpectedly.

## Test/Build Signals
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Representative assertions in this script include `run_make -O -e FAIL TESTS="$tests" check`; `run_make -e FAIL TESTS="$tests" test-suite.log`; `diff exp got`.
