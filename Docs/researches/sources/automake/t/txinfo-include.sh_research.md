# Research: sources/automake/t/txinfo-include.sh

## Purpose
This shell test exercises `txinfo-include.sh` by building a focused regression scenario around Texinfo input files using @include directives.  Check both in-tree and VPATH builds, and both top-level and subdir input. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Local shell helpers: `check_info_contents()`, `get_info_names()`, `check_expected()` package repeated setup, recheck, or assertion logic inside the script.
- Fixture artifacts are created in-place, including `Makefile.am`, `main.texi`, `one.texi`, `two.texi`, `three.texi`, `sub/more.texi`, `sub/desc.texi`, `sub/hist.texi`, plus 1 more fixture paths; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it uses local helper functions to collapse repeated recheck or assertion sequences; then it validates stdout, log files, counts, and file-system side effects with shell assertions.
- The flow also includes a distribution pass to prove that the same metadata works after packaging and in out-of-tree rebuilds.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `echo`, `cat`, `mkdir`, `find`, `diff`, `aclocal`, `automake`, `./configure`, `test`, `../configure`, and additional standard shell tools.
- Texinfo-oriented cases implicitly depend on Automake's info-rule generation and on `makeinfo`-style tooling being present or stubbed by the harness.

## Integration Points
- Texinfo cases integrate with generated `info`, `dvi`, `html`, `pdf`, or clean/dist rules, so they validate Automake's documentation dependency graph rather than application code.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.
- Distribution and archive tests are sensitive to helper tool availability and to Automake's generated rule names, which makes them higher-maintenance than simple compile checks.
- Toolchain-oriented fixtures rely on stubbed or discovered external tools; environment drift can change whether the test exercises the intended branch.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE --add-missing`; `./configure`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, golden-file comparisons via `diff`, file existence or numeric assertions via `test`.
