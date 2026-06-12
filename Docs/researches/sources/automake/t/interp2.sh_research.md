# Research: sources/automake/t/interp2.sh

## Purpose
Test to make sure variable interpolation doesn't break other features.  Report from Joel N. Weber, II.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_PATH_X`, `AC_PATH_XTRA`
- key `Makefile.am` assignments: `noinst_PROGRAMS = x`, `x_SOURCES = x.c`, `x_LDADD = $(X_EXTRA_LIBS)`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_PATH_X; AC_PATH_XTRA.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `noinst_PROGRAMS`, `x_SOURCES`, `x_LDADD`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
