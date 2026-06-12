# Research: sources/automake/t/extra-programs-and-libs.sh

## Purpose
Ensure we warn about substitutions in bin_PROGRAMS if EXTRA_PROGRAMS are missing; but only if the former is not AC_SUBSTed itself (lib_LIBRARIES is in the same boat here).

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AC_SUBST([lib_LIBRARIES])`, `AC_SUBST([bins])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `bin_PROGRAMS = @bins@`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AM_PROG_AR; AC_PROG_RANLIB; AC_SUBST([lib_LIBRARIES]); AC_SUBST([bins]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`.
- Those inputs are translated into generated build files through `$ACLOCAL`.
- The script decides success or failure through assertions like `AUTOMAKE_fails`, `grep 'bin_PROGRAMS.*contains configure substitution' stderr`, `grep 'lib_LIBRARIES.*contains configure substitution' stderr && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `AUTOMAKE_fails`, `grep 'bin_PROGRAMS.*contains configure substitution' stderr`, `grep 'lib_LIBRARIES.*contains configure substitution' stderr && exit 1`.
