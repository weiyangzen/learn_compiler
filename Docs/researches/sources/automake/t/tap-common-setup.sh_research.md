# Research: sources/automake/t/tap-common-setup.sh

## Purpose
tap-common-setup.sh is a focused Automake regression test. The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases. It stages Autoconf inputs using macros such as `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `TEST_LOG_DRIVER`, `TEST_LOG_COMPILER`, `TESTS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_OUTPUT`.
- Important Automake variables or rule knobs: `TEST_LOG_DRIVER`, `TEST_LOG_COMPILER`, `TESTS`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script.

## Integration Points
- Autoconf integration is driven through `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `TEST_LOG_DRIVER`, `TEST_LOG_COMPILER`, `TESTS`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- TAP expectations mix parser semantics with presentation rules; changes in logging or normalization can shift pass/error classifications unexpectedly.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Success is signaled by the scripted command sequence completing without tripping the harness failure helpers.
