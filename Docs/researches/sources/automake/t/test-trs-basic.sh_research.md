# Research: sources/automake/t/test-trs-basic.sh

## Purpose
This shell test exercises `test-trs-basic.sh` by building a focused regression scenario around The 'test-suite.stamp' file and the '.trs' files get created by "make check" and removed by "make clean" and "make mostlyclean". It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Key shell variables: `FOO_STATUS` drive fixture selection, harness flags, or expected outcome modes.
- Fixture artifacts are created in-place, including `Makefile.am`, `foo.test`, `bar.sh`, `sub/zardoz.test`, `unrelated.trs`, `sub/foo.trs`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `mkdir`, `aclocal`, `automake`, `$srcdir/configure`, `test`, `rm`, `run_make`.

## Integration Points
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Most risk is maintenance risk: the script is short, but it hard-codes exact harness behavior and fixture names, so adjacent harness refactors can invalidate the expectations.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `$srcdir/configure`; `run_make TESTS='foo.test foo2.sh foo-log foolog.test a.log.b.sh 0.exe' tb`; plus additional build invocations.
- Secondary verification signals include file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `TESTS`, `TEST_EXTENSIONS`.
