# Research: sources/automake/t/lex-lib.sh

## Purpose
Check that we can provide a personal 'yywrap' function in a custom library. See also test 'lex-lib-external.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `LEXLIB=libmylex.a`, `AC_PROG_LEX`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `bin_PROGRAMS = lexer`, `lexer_SOURCES = foo.l`, `lexer_LDADD = $(LEXLIB)`, `EXTRA_lexer_DEPENDENCIES = $(LEXLIB)`, `noinst_LIBRARIES = libmylex.a`, `libmylex_a_SOURCES = mu.c`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AM_PROG_AR; AC_PROG_RANLIB; LEXLIB=libmylex.a; AC_PROG_LEX; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `bin_PROGRAMS`, `lexer_SOURCES`, `lexer_LDADD`, `EXTRA_lexer_DEPENDENCIES`, `noinst_LIBRARIES`.
- Additional fixtures are created in the temporary tree, including `mu.c`, `foo.l`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE`.
- The script decides success or failure through assertions like `test -f foo.c`, `test -f libmylex.a`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc lex'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -f foo.c`, `test -f libmylex.a`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
