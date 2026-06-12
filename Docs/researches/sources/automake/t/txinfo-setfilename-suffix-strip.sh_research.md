# Research: sources/automake/t/txinfo-setfilename-suffix-strip.sh

## Purpose
This shell test is a focused regression for `txinfo-setfilename-suffix-strip.sh`, targeting the `txinfo setfilename suffix strip` behavior exposed through an Automake-generated build or test harness run. It encodes expectations as small fixture files plus post-run assertions.

## Important APIs/Data Structures
- Harness entry points: `test-init.sh` supply the shared test environment and helper functions.

## Control Flow
- The script follows a linear harness pattern: it boots the Automake test harness by sourcing the shared shell setup; then it validates stdout, log files, counts, and file-system side effects with shell assertions.

## Dependencies
- Shared shell helpers from `test-init.sh` are required for macros such as `run_make`, skipping logic, and path setup.
- External command dependencies visible in the script include `echo`, `cat`, `aclocal`, `automake`.
- Texinfo-oriented cases implicitly depend on Automake's info-rule generation and on `makeinfo`-style tooling being present or stubbed by the harness.

## Integration Points
- Texinfo cases integrate with generated `info`, `dvi`, `html`, `pdf`, or clean/dist rules, so they validate Automake's documentation dependency graph rather than application code.

## Risks
- Toolchain-oriented fixtures rely on stubbed or discovered external tools; environment drift can change whether the test exercises the intended branch.

## Test/Build Signals
- Primary execution signals come from: `$ACLOCAL`; `$AUTOMAKE --add-missing`.
