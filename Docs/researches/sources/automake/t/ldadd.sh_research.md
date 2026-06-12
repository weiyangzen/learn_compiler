# Research: sources/automake/t/ldadd.sh

## Purpose
Check to make sure incorrect LDADD usage is diagnosed.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_PROG_LIBTOOL`, `AC_SUBST([LTLIBOBJS], [q.lo])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `lib_LTLIBRARIES = libtu.la`, `libtu_la_SOURCES = foo.c`, `libtu_la_LDADD = @LTLIBOBJS@`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_PROG_LIBTOOL; AC_SUBST([LTLIBOBJS], [q.lo]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `lib_LTLIBRARIES`, `libtu_la_SOURCES`, `libtu_la_LDADD`.
- Those inputs are translated into generated build files through `$ACLOCAL`.
- The script decides success or failure through assertions like `$ACLOCAL || exit 1`, `AUTOMAKE_fails -Wno-extra-portability`, `grep "libtu_la_LDADD" stderr`, `grep " use 'libtu_la_LIBADD'" stderr`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `libtool`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `$ACLOCAL || exit 1`, `AUTOMAKE_fails -Wno-extra-portability`, `grep "libtu_la_LDADD" stderr`, `grep " use 'libtu_la_LIBADD'" stderr`.
