# Research: sources/automake/t/lex.sh

## Purpose
Test to make sure that lex source generates correct target.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AM_PROG_LEX`
- key `Makefile.am` assignments: `bin_PROGRAMS = zot`, `zot_SOURCES = joe.l`, `LDADD = @LEXLIB@`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AM_PROG_LEX.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `zot_SOURCES`, `LDADD`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `$FGREP '$(LEX)' Makefile.in`, `$FGREP joel Makefile.in && exit 1`.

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
- Primary success signals are shell assertions such as `$FGREP '$(LEX)' Makefile.in`, `$FGREP joel Makefile.in && exit 1`.
