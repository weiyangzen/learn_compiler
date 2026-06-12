# Research: sources/automake/t/lexvpath.sh

## Purpose
This test checks that dependent files are updated before including in the distribution.  'lexer.c' depends on 'lexer.l'.  The latter is updated so that 'lexer.c' should be rebuild.  Then we are running 'make' and 'make distdir' and check whether the version of 'lexer.c' to be distributed is up to date. Please keep this in sync with sister test 'yaccvpath.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_CONFIG_FILES([lexoutroot])`, `AC_PROG_CC`, `AC_PROG_LEX`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `bin_PROGRAMS = foo`, `foo_SOURCES = lexer.l foo.c`, `LDADD = $(LEXLIB)`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_CONFIG_FILES([lexoutroot]); AC_PROG_CC; AC_PROG_LEX; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `bin_PROGRAMS`, `foo_SOURCES`, `LDADD`.
- Additional fixtures are created in the temporary tree, including `lexoutroot.in`, `lexer.l`, `foo.c`, `../lexer.l`, `../lexer.l`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE`, `$MAKE distdir`, `$MAKE distdir`.
- The script decides success or failure through assertions like `test -n "$LEX_OUTPUT_ROOT" # Sanity check.`, `$FGREP '/*fubar*/' $distdir/lexer.c`, `$FGREP '/*maude*/' $distdir/lexer.c`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc lex'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -n "$LEX_OUTPUT_ROOT" # Sanity check.`, `$FGREP '/*fubar*/' $distdir/lexer.c`, `$FGREP '/*maude*/' $distdir/lexer.c`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
