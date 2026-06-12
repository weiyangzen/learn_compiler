# Research: sources/automake/t/txinfo-without-info-suffix.sh

## Purpose
This shell test exercises `txinfo-without-info-suffix.sh` by building a focused regression scenario around Test to make sure .info-less @setfilename works. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `textutils.texi`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it runs generated make targets directly to trigger the behavior under test; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- The flow also includes a distribution pass to prove that the same metadata works after packaging and in out-of-tree rebuilds.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `aclocal`, `automake`, `grep`, `./configure`.
- Texinfo-oriented cases implicitly depend on Automake's info-rule generation and on `makeinfo`-style tooling being present or stubbed by the harness.

## Integration Points
- Texinfo cases integrate with generated `info`, `dvi`, `html`, `pdf`, or clean/dist rules, so they validate Automake's documentation dependency graph rather than application code.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Distribution and archive tests are sensitive to helper tool availability and to Automake's generated rule names, which makes them higher-maintenance than simple compile checks.
- Toolchain-oriented fixtures rely on stubbed or discovered external tools; environment drift can change whether the test exercises the intended branch.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a -Wno-obsolete`; `./configure`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
- The test also probes build-system switches such as `INFO_DEPS`.
