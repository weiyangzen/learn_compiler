# Research: sources/automake/t/txinfo-unrecognized-extension.sh

## Purpose
This shell test exercises `txinfo-unrecognized-extension.sh` by building a focused regression scenario around Test that automake complains properly when the files with unrecognized extensions are passed to the TEXINFOS primary. It checks how Automake's generated rules and test harness classify outputs, diagnostics, or artifacts for this case.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.
- Fixture artifacts are created in-place, including `Makefile.am`, `foobar.foo`, `bazquux.tex`, `zardoz.c`, `texinfo.tex`; these files act as the test data structures consumed by `make`, the TAP driver, or generated tools.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it writes temporary input files or executable test fixtures that model the target edge case; then it iterates over variant flags or generated fixture combinations to cover multiple parser paths; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `cat`, `echo`, `aclocal`, `grep`.
- Texinfo-oriented cases implicitly depend on Automake's info-rule generation and on `makeinfo`-style tooling being present or stubbed by the harness.

## Integration Points
- Texinfo cases integrate with generated `info`, `dvi`, `html`, `pdf`, or clean/dist rules, so they validate Automake's documentation dependency graph rather than application code.

## Risks
- Assertions are string-exact in several places, so small wording or whitespace changes in generated diagnostics can break the test even when behavior is otherwise correct.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`.
- Secondary verification signals include stdout/log pattern matching via `grep`/`fgrep`.
