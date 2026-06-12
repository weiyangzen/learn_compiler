# Research: sources/automake/t/lex-nodist.sh

## Purpose
Checks for .c files derived from non-distributed .l sources. The test 'lex-pr204.sh' does similar check with AM_MAINTAINER_MODE enabled. The tests 'yacc-nodist.sh' and 'yacc-pr204.sh' does similar checks for yacc-generated .c and .h files.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `dnl Sister test 'lex-pr204.sh' should use 'AC_PROG_LEX' instead.`, `AM_PROG_LEX`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `bin_PROGRAMS = prog`, `prog_SOURCES = main.c`, `nodist_prog_SOURCES = lexer.l`, `prog_LDADD = $(LEXLIB)`, `CLEANFILES = $(nodist_prog_SOURCES)`
- explicit make targets/rules: `.PHONY`, `test-build`, `test-dist`, `check-local`, `lexer.l`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; dnl Sister test 'lex-pr204.sh' should use 'AC_PROG_LEX' instead.; AM_PROG_LEX; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `bin_PROGRAMS`, `prog_SOURCES`, `nodist_prog_SOURCES`, `prog_LDADD`, `CLEANFILES` and defines helper targets like `.PHONY`, `test-build`, `test-dist`, `check-local`, `lexer.l`.
- Additional fixtures are created in the temporary tree, including `main.c`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE`, `$MAKE test-build`, `$MAKE test-dist`, `$MAKE distcheck`.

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
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
