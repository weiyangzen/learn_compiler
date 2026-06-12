# Research: sources/automake/t/help2.sh

## Purpose
Make sure --help and --version work, even when the current directory contains a broken configure.ac and a broken acinclude.m4.

## Important APIs/Data Structures
- the script mostly interacts through shell commands and the shared `test-init.sh` helpers rather than custom functions

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `$ACLOCAL 2>stderr && { cat stderr >&2; exit 1; }`, `$FGREP acinclude.m4 stderr`, `$FGREP configure.ac stderr`, `AUTOMAKE_fails`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- The script integrates mainly through the shared Automake test harness and the generated files it inspects or executes.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `$ACLOCAL 2>stderr && { cat stderr >&2; exit 1; }`, `$FGREP acinclude.m4 stderr`, `$FGREP configure.ac stderr`, `AUTOMAKE_fails`.
