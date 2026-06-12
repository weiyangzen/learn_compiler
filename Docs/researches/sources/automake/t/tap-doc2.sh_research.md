# Research: sources/automake/t/tap-doc2.sh

## Purpose
Check that an example given in the documentation really works. See section "Using the TAP test protocol", subsection "Use TAP with the Automake test harness". The script relies on `tap-setup.sh` or `fetch_tap_driver` to exercise Automake's TAP driver, log collation, result mapping, and parser edge cases. It stages Autoconf inputs using macros such as `AM_TAP_AWK`, `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`. On the Automake side it manipulates variables/rules including `TEST_LOG_DRIVER`, `TESTS`, `EXTRA_DIST`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AM_TAP_AWK`, `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`, `AC_REQUIRE_AUX_FILE`, `AC_OUTPUT`, `AM_TEST_LOG_DRIVER_FLAGS`.
- Important Automake variables or rule knobs: `TEST_LOG_DRIVER`, `TESTS`, `EXTRA_DIST`.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are the generated `configure` script, `make`.

## Integration Points
- Autoconf integration is driven through `AM_TAP_AWK`, `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`, `AC_REQUIRE_AUX_FILE`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `TEST_LOG_DRIVER`, `TESTS`, `EXTRA_DIST`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- TAP expectations mix parser semantics with presentation rules; changes in logging or normalization can shift pass/error classifications unexpectedly.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- `make distcheck` is used, which is a stronger packaging/installability signal than a plain build.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `run_make -O -e FAIL check`; `diff exp got`; `grep 'Please report this to bug-automake@gnu\.org' stdout`; `run_make -O check \`; `diff exp got`.
