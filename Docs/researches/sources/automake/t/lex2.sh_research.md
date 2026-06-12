# Research: sources/automake/t/lex2.sh

## Purpose
Make sure that Automake suggest using AM_PROG_LEX when a lexer is used.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`
- key `Makefile.am` assignments: `bin_PROGRAMS = zot`, `zot_SOURCES = joe.l`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `zot_SOURCES`.
- Those inputs are translated into generated build files through `$ACLOCAL`.
- The script decides success or failure through assertions like `AUTOMAKE_fails -a`, `grep 'LEX.* undefined' stderr`, `grep 'add .*AM_PROG_LEX' stderr`.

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
- Autotools generation is healthy only if `$ACLOCAL` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `AUTOMAKE_fails -a`, `grep 'LEX.* undefined' stderr`, `grep 'add .*AM_PROG_LEX' stderr`.
