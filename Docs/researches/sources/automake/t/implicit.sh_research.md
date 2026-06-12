# Research: sources/automake/t/implicit.sh

## Purpose
Test to make sure implicit .o's are listed as appropriate.  Report from Henrik Frystyk Nielsen.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`
- key `Makefile.am` assignments: `noinst_PROGRAMS = libapp_1`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `noinst_PROGRAMS`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `grep '^libapp_1_OBJECTS' Makefile.in | $FGREP '.$(OBJEXT)'`.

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
- Primary success signals are shell assertions such as `grep '^libapp_1_OBJECTS' Makefile.in | $FGREP '.$(OBJEXT)'`.
