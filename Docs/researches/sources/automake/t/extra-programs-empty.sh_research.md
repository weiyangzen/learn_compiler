# Research: sources/automake/t/extra-programs-empty.sh

## Purpose
Test that EXTRA_PROGRAMS doesn't get removed because it is empty. This check has been introduced in commit 'Release-1-9-254-g9d0eaef' into the former test 'subst2.test'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_CONFIG_FILES([Makefile2 Makefile3])`, `AC_SUBST([prog])`, `AC_PROG_CC`, `AC_OUTPUT`
- key `Makefile.am` assignments: `EXTRA_PROGRAMS =`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_CONFIG_FILES([Makefile2 Makefile3]); AC_SUBST([prog]); AC_PROG_CC; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `EXTRA_PROGRAMS`.
- Additional fixtures are created in the temporary tree, including `Makefile2.am`, `Makefile3.am`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `grep '^EXTRA_PROGRAMS = *$' Makefile.in`, `grep '^EXTRA_PROGRAMS = *$' Makefile2.in`, `grep '^EXTRA_PROGRAMS =' Makefile3.in`.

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
- Primary success signals are shell assertions such as `grep '^EXTRA_PROGRAMS = *$' Makefile.in`, `grep '^EXTRA_PROGRAMS = *$' Makefile2.in`, `grep '^EXTRA_PROGRAMS =' Makefile3.in`.
