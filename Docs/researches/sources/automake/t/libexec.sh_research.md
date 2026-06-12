# Research: sources/automake/t/libexec.sh

## Purpose
PROGRAMS and LIBRARIES can be installed in (pkg)libexecdir.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_OUTPUT`
- key `Makefile.am` assignments: `libexec_PROGRAMS = foo`, `pkglibexec_PROGRAMS = bar`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `libexec_PROGRAMS`, `pkglibexec_PROGRAMS`.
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
