# Research: sources/automake/t/help4.sh

## Purpose
Check that the first among --help and --version to be specified on the command line takes precedence over the following one.

## Important APIs/Data Structures
- local shell functions: `escape_dots()`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `$ACLOCAL --version --help >stdout || { cat stdout; exit 1; }`, `grep "^aclocal.*$apiversion_rx" stdout`, `grep "^Usage" stdout && exit 1`, `$ACLOCAL --help --version >stdout || { cat stdout; exit 1; }`, `grep "^Usage" stdout`, `grep "^aclocal.*$apiversion_rx" stdout && exit 1`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- The script integrates mainly through the shared Automake test harness and the generated files it inspects or executes.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- Helper functions defined inside the script are part of the oracle; bugs there can hide Automake regressions or introduce false positives.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `$ACLOCAL --version --help >stdout || { cat stdout; exit 1; }`, `grep "^aclocal.*$apiversion_rx" stdout`, `grep "^Usage" stdout && exit 1`, `$ACLOCAL --help --version >stdout || { cat stdout; exit 1; }`, `grep "^Usage" stdout`, `grep "^aclocal.*$apiversion_rx" stdout && exit 1`, ....
