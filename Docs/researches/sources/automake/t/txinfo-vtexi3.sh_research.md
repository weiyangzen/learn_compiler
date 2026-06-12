# Research: sources/automake/t/txinfo-vtexi3.sh

## Purpose
This shell test exercises `txinfo-vtexi3.sh` by building a focused regression scenario around See also the related test 'txinfo-vtexi4.sh', which does similar checks, but for version.texi only, and requires makeinfo, tex and texi2dvi. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Key shell variables: `TEX` drive fixture selection, harness flags, or expected outcome modes.
- Local shell helpers: `do_check()` package repeated setup, recheck, or assertion logic inside the script.
- Fixture artifacts are created in-place, including `configure.ac`, `Makefile.am`, `foobar.texi`, `quux.texi`, `zardoz.texi`, `texinfo.tex`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it runs generated make targets directly to trigger the behavior under test; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `cp`, `aclocal`, `automake`, `grep`, `mkdir`, `../configure`, `$sleep`, `touch`, `ls`, and additional standard shell tools.
- Texinfo-oriented cases implicitly depend on Automake's info-rule generation and on `makeinfo`-style tooling being present or stubbed by the harness.

## Integration Points
- Texinfo cases integrate with generated `info`, `dvi`, `html`, `pdf`, or clean/dist rules, so they validate Automake's documentation dependency graph rather than application code.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Timestamp-sensitive phases can be flaky on slow or coarse-grained file systems because rerun decisions depend on mtime ordering.
- Toolchain-oriented fixtures rely on stubbed or discovered external tools; environment drift can change whether the test exercises the intended branch.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE`; `$sleep`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, golden-file comparisons via `diff`.
- The test also probes build-system switches such as `AM_INIT_AUTOMAKE`.
