# Research: sources/automake/t/instman.sh

## Purpose
Make sure the MKDIR_P invocation is correct in install-man target.  Bug reported by Gordon Irlam <gordoni@cygnus.com>.

## Important APIs/Data Structures
- key `Makefile.am` assignments: `man_MANS = frob.8`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `man_MANS`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `grep 'MKDIR_P' Makefile.in # For debugging.`, `test $(grep -c '[^(/]MKDIR_P' Makefile.in) -eq 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep 'MKDIR_P' Makefile.in # For debugging.`, `test $(grep -c '[^(/]MKDIR_P' Makefile.in) -eq 1`.
