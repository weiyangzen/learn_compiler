# Research: sources/automake/t/txinfo-no-texi-but-texi-in.sh

## Purpose
This shell test exercises `txinfo-no-texi-but-texi-in.sh` by building a focused regression scenario around Check if Automake doesn't exit with an error for Texinfo output files without a direct input file, but with a matching input file processed by 'configure' (file.texi.in). https://debbugs.gnu.org/cgi/bugreport.cgi?bug=54063#41 This also tests an @setfilename that is different from the file name, and the lack of any @setfilename, in the case of using .texi.in. (See scan_texinfo_file in automake.). It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `main.texi.in`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `echo`, `cat`, `aclocal`, `automake`, `grep`.
- Texinfo-oriented cases implicitly depend on Automake's info-rule generation and on `makeinfo`-style tooling being present or stubbed by the harness.

## Integration Points
- Texinfo cases integrate with generated `info`, `dvi`, `html`, `pdf`, or clean/dist rules, so they validate Automake's documentation dependency graph rather than application code.

## Risks
- Toolchain-oriented fixtures rely on stubbed or discovered external tools; environment drift can change whether the test exercises the intended branch.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE --add-missing`; `$AUTOMAKE`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
