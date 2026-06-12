# Research: sources/automake/t/lex-lib-external.sh

## Purpose
Check that we can get use the 'yywrap' function from a system-wide library, if that's available.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_PROG_RANLIB`, `AC_PROG_LEX`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `bin_PROGRAMS = lexer`, `lexer_SOURCES = foo.l`, `lexer_LDADD = $(LEXLIB)`
- explicit make targets/rules: `.PHONY`, `have-lexlib`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_PROG_RANLIB; AC_PROG_LEX; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `bin_PROGRAMS`, `lexer_SOURCES`, `lexer_LDADD` and defines helper targets like `.PHONY`, `have-lexlib`.
- Additional fixtures are created in the temporary tree, including `foo.l`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE have-lexlib || skip_ "no system-wide lex library found"`, `$MAKE all`.
- The script decides success or failure through assertions like `echo BAD | ./lexer && exit 1`.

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
- Primary success signals are shell assertions such as `echo BAD | ./lexer && exit 1`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
