# Research: sources/automake/t/vala-grepping.sh

## Purpose
This shell test exercises `vala-grepping.sh` by building a focused regression scenario around Basic "grepping" test on vala support. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `acinclude.m4`, `Makefile.am`, `sub/Makefile.am`, `ltmain.sh`, `config.sub`, `config.guess`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `mkdir`, `aclocal`, `automake`, `grep`, `test`.
- Vala-oriented cases depend on `valac` discovery or on stub compiler scripts placed earlier in `PATH`.

## Integration Points
- Vala cases integrate Automake language support with compiler detection, generated headers/vapi files, and distribution checks across nested Makefiles.
- This case also touches Autoconf macro scanning, because the assertions depend on which macros Automake treats as used or distributable.

## Risks
- Toolchain-oriented fixtures rely on stubbed or discovered external tools; environment drift can change whether the test exercises the intended branch.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE -a`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`, file existence or numeric assertions via `test`.
- The test also probes build-system switches such as `VALAC`, `VALAFLAGS`.
