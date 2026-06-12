# Research: sources/automake/t/flibs.sh

## Purpose
Make sure 'AC_F77_LIBRARY_LDFLAGS' works properly. Matthew D. Langston <langston@SLAC.Stanford.EDU>

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_F77`, `AC_F77_LIBRARY_LDFLAGS`
- key `Makefile.am` assignments: `bin_PROGRAMS = zardoz`, `zardoz_SOURCES = zardoz.f`, `zardoz_LDADD = @FLIBS@`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_F77; AC_F77_LIBRARY_LDFLAGS.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `zardoz_SOURCES`, `zardoz_LDADD`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `grep '@FLIBS@' Makefile.in`.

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
- Primary success signals are shell assertions such as `grep '@FLIBS@' Makefile.in`.
