# Research: sources/automake/t/interp.sh

## Purpose
Test to make sure variable interpolation works.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`
- key `Makefile.am` assignments: `bin_PROGRAMS = foo`, `xs = a.c b.c`, `foo_SOURCES = c.c $(xs)`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `xs`, `foo_SOURCES`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `$FGREP ' a.$(OBJEXT)' Makefile.in`, `$FGREP ' b.$(OBJEXT)' Makefile.in`, `$FGREP ' c.$(OBJEXT)' Makefile.in`.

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
- Primary success signals are shell assertions such as `$FGREP ' a.$(OBJEXT)' Makefile.in`, `$FGREP ' b.$(OBJEXT)' Makefile.in`, `$FGREP ' c.$(OBJEXT)' Makefile.in`.
