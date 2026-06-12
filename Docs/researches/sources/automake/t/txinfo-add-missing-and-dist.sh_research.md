# Research: sources/automake/t/txinfo-add-missing-and-dist.sh

## Purpose
This shell test exercises `txinfo-add-missing-and-dist.sh` by building a focused regression scenario around Test to make sure texinfo.tex is correctly installed and disted by -a when we're using AC_CONFIG_AUX_DIR.  Bug report by by Per Cederqvist. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `configure.ac`, `Makefile.am`, `textutils.texi`, `textutils.info`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it runs generated make targets directly to trigger the behavior under test; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `echo`, `ls`, `test`, `mkdir`, `aclocal`, `automake`, `./configure`, `$sleep`.
- Texinfo-oriented cases implicitly depend on Automake's info-rule generation and on `makeinfo`-style tooling being present or stubbed by the harness.

## Integration Points
- Texinfo cases integrate with generated `info`, `dvi`, `html`, `pdf`, or clean/dist rules, so they validate Automake's documentation dependency graph rather than application code.

## Risks
- Timestamp-sensitive phases can be flaky on slow or coarse-grained file systems because rerun decisions depend on mtime ordering.
- Toolchain-oriented fixtures rely on stubbed or discovered external tools; environment drift can change whether the test exercises the intended branch.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`; `./configure`; `$sleep`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `AM_INIT_AUTOMAKE`.
