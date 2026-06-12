# Research: sources/automake/t/ext.sh

## Purpose
Test to make sure extensions are set correctly for various languages.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_F77`, `AC_PROG_FC`, `AC_PROG_OBJC`, `AC_PROG_OBJCXX`, `AM_PROG_UPC`
- key `Makefile.am` assignments: `bin_PROGRAMS = foo`, `foo_SOURCES = 1.f 2.for 3.f90 4.f95 5.F 6.F90 7.F95 8.r 9.m 10.mm 11.upc`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_F77; AC_PROG_FC; AC_PROG_OBJC; AC_PROG_OBJCXX; AM_PROG_UPC.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `foo_SOURCES`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `grep "^\.$ext\.o:" Makefile.in`, `grep "^$ext\.o:" Makefile.in && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep "^\.$ext\.o:" Makefile.in`, `grep "^$ext\.o:" Makefile.in && exit 1`.
