# Research: sources/automake/t/tap-whitespace-normalization.sh

## Purpose
This shell test exercises `tap-whitespace-normalization.sh` by building a focused regression scenario around TAP support: whitespace normalization (or lack thereof) in the testsuite progress output on console.  We keep all of these checks here in a single script so that a potential cosmetic change in the output format won't force us to tweak dozens of other tests (hopefully). See also related test 'tap-todo-skip-whitespace.sh'. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh`, `tap-setup.sh` supply the shared test environment and helper functions.
- Key shell variables: `LC_ALL` drive fixture selection, harness flags, or expected outcome modes.
- Fixture artifacts are created in-place, including `Makefile.am`, `numbers.test`, `description.test`, `bailout.test`, `bailout2.test`, `cmnt.test`, `exp`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it invokes `run_make` for `check`, `recheck`, install/uninstall, or format-specific build targets; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh`, `tap-setup.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `echo`, `chmod`, `run_make`, `mv`, `diff`.

## Integration Points
- The script integrates with Automake's TAP harness, especially how generated log drivers translate raw TAP streams into console progress lines, `.log` files, `.trs` metadata, and testsuite summaries.
- Custom test-driver cases bind Makefile variables such as `TEST_LOG_DRIVER`, `TEST_EXTENSIONS`, and `XFAIL_TESTS` to Automake's per-test execution templates.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Permission-based checks assume Unix file mode semantics and may be less portable on restricted or non-POSIX environments.
- The case targets parser edge conditions; if the TAP classifier changes precedence between skip, bailout, and plan errors, multiple assertions in the file can need coordinated updates.

## Test/Build Signals
- Primary execution signals come from: `run_make -O -e FAIL check`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, golden-file comparisons via `diff`.
- The test also probes build-system switches such as `TESTS`, `TEST_LOG_DRIVER`, `TEST_LOG_DRIVER_FLAGS`, `FAIL`.
