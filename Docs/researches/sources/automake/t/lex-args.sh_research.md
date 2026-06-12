# Research: sources/automake/t/lex-args.sh

## Purpose
Autoconf 2.70 requires AC_PROG_LEX to be called with either 'yywrap' or 'noyywrap' as the parameter (previously, the macro had no parameters). After updating AM_PROG_LEX, check that either the required parameter values are passed down to AC_PROG_LEX, the defaults are used, or a warning is issued (and the default is used). (parts copied from t/lex-clean.sh)

## Important APIs/Data Structures
- key `Makefile.am` assignments: `bin_PROGRAMS = foo`, `foo_SOURCES = main.c lexer.l`, `LDADD = $(LEXLIB)`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `foo_SOURCES`, `LDADD`.
- Additional fixtures are created in the temporary tree, including `lexer.l`, `main.c`.
- Those inputs are translated into generated build files through `$ACLOCAL`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc lex'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL` complete without triggering harness failure paths.
