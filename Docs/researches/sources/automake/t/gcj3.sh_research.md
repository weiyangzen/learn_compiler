# Research: sources/automake/t/gcj3.sh

## Purpose
Make sure dependency tracking works for java.

## Important APIs/Data Structures
- embedded `configure.ac` program: `_AM_DEPENDENCIES([GCJ])`, `AC_SUBST([GCJ])`
- key `Makefile.am` assignments: `bin_PROGRAMS = convert`, `convert_SOURCES = x/y/convert.java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: _AM_DEPENDENCIES([GCJ]); AC_SUBST([GCJ]).
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `convert_SOURCES`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `test $($FGREP -c depcomp Makefile.in) -gt 1`.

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
- Primary success signals are shell assertions such as `test $($FGREP -c depcomp Makefile.in) -gt 1`.
