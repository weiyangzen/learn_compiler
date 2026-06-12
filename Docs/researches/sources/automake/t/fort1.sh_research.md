# Research: sources/automake/t/fort1.sh

## Purpose
Test that Automake suggests using AC_PROG_F77/FC if Fortran sources are used.

## Important APIs/Data Structures
- key `Makefile.am` assignments: `bin_PROGRAMS = hello`, `hello_SOURCES = hello.f foo.f95`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `hello_SOURCES`.
- Those inputs are translated into generated build files through `$ACLOCAL`.
- The script decides success or failure through assertions like `AUTOMAKE_fails`, `grep AC_PROG_F77 stderr`, `grep AC_PROG_FC stderr`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `AUTOMAKE_fails`, `grep AC_PROG_F77 stderr`, `grep AC_PROG_FC stderr`.
