# Research: sources/automake/t/forcemiss2.sh

## Purpose
Test to make sure that 'automake --force-missing' works, even with symlinked files.

## Important APIs/Data Structures
- the script mostly interacts through shell commands and the shared `test-init.sh` helpers rather than custom functions

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `test -f install-sh`, `grep zot install-sh && exit 1`, `diff foo foo2`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -f install-sh`, `grep zot install-sh && exit 1`, `diff foo foo2`.
