# Research: sources/automake/t/gnuwarn.sh

## Purpose
Check that Automake warns about user variables being overridden.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_OUTPUT`
- key `Makefile.am` assignments: `CFLAGS += -I..`, `LDFLAGS = -lfoo`, `CXXFLAGS = -Wall`, `bin_PROGRAMS = bar`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `CFLAGS +`, `LDFLAGS`, `CXXFLAGS`, `bin_PROGRAMS`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `AUTOMAKE_fails --add-missing --gnu`, `grep '^Makefile\.am:1:.*CFLAGS' stderr`, `grep '^Makefile\.am:2:.*LDFLAGS' stderr`, `grep CXXFLAGS stderr && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `AUTOMAKE_fails --add-missing --gnu`, `grep '^Makefile\.am:1:.*CFLAGS' stderr`, `grep '^Makefile\.am:2:.*LDFLAGS' stderr`, `grep CXXFLAGS stderr && exit 1`.
