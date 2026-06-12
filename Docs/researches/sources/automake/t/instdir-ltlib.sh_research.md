# Research: sources/automake/t/instdir-ltlib.sh

## Purpose
If $(libdir) or $(pyexecdir) is the empty string, then nothing should be installed there, and in fact libtool will refuse to link due to the missing argument for -rpath: /bin/sh ./libtool [...] -rpath  libfoo.lo libtool:   error: only absolute run-paths are allowed (Hopefully the error message will be improved.) Thus this test is expected to fail.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AM_PATH_PYTHON`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AUTOMAKE_OPTIONS = subdir-objects`, `bin_PROGRAMS = p`, `nobase_bin_PROGRAMS = np sub/np`, `lib_LTLIBRARIES = libfoo.la`, `nobase_lib_LTLIBRARIES = libnfoo.la sub/libnfoo.la`, `pyexec_LTLIBRARIES = libpy.la`, `nobase_pyexec_LTLIBRARIES = libnpy.la sub/libnpy.la`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AM_PROG_AR; AC_PROG_LIBTOOL; AM_PATH_PYTHON; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `nobase_bin_PROGRAMS`, `lib_LTLIBRARIES`, `nobase_lib_LTLIBRARIES`, `pyexec_LTLIBRARIES`.
- Additional fixtures are created in the temporary tree, including `p.c`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc libtoolize'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
