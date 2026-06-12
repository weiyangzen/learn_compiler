# Research: sources/automake/t/lex-pr204.sh

## Purpose
Related to PR 204. C sources derived from nodist_ lex sources should not be distributed. See also related test 'lex-nodist.sh'. The tests 'yacc-nodist.sh' and 'yacc-pr204.sh' does similar checks for yacc-generated .c and .h files.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_MAINTAINER_MODE`, `AC_PROG_CC`, `dnl We use AC_PROG_LEX deliberately.`, `dnl Sister 'lex-nodist.sh' should use 'AM_PROG_LEX' instead.`, `AC_PROG_LEX`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `EXTRA_PROGRAMS = foo`, `LEXER2 = lexer2.l`, `nodist_foo_SOURCES = lexer.l $(LEXER2)`
- explicit make targets/rules: `distdirtest`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_MAINTAINER_MODE; AC_PROG_CC; dnl We use AC_PROG_LEX deliberately.; dnl Sister 'lex-nodist.sh' should use 'AM_PROG_LEX' instead.; AC_PROG_LEX; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `EXTRA_PROGRAMS`, `LEXER2`, `nodist_foo_SOURCES` and defines helper targets like `distdirtest`.
- Additional fixtures are created in the temporary tree, including `lexer.l`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE distdirtest`, `$MAKE lexer.c lexer2.c`, `$MAKE lexer.c lexer2.c`.
- The script decides success or failure through assertions like `test -f lexer.c`, `test -f lexer2.c`, `is_newest lexer.c lexer.l`, `is_newest lexer2.c lexer2.l`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc lex'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -f lexer.c`, `test -f lexer2.c`, `is_newest lexer.c lexer.l`, `is_newest lexer2.c lexer2.l`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
