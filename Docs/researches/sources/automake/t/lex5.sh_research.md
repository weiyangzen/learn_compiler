# Research: sources/automake/t/lex5.sh

## Purpose
Test for subdir lexers.

## Important APIs/Data Structures
- local shell functions: `main()`
- embedded `configure.ac` program: `AC_PROG_CC`, `AM_PROG_LEX`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AUTOMAKE_OPTIONS  = subdir-objects`, `LDADD             = @LEXLIB@`, `AM_LFLAGS         = --never-interactive`, `bin_PROGRAMS    = foo/foo`, `foo_foo_SOURCES = foo/foo.l`, `EXTRA_foo_foo_SOURCES = foo/foo2.l`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AM_PROG_LEX; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AUTOMAKE_OPTIONS`, `LDADD`, `AM_LFLAGS`, `bin_PROGRAMS`, `foo_foo_SOURCES`, `EXTRA_foo_foo_SOURCES`.
- Additional fixtures are created in the temporary tree, including `foo/foo.l`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE foo/foo.o`, `$MAKE foo/foo2.o`.
- The script decides success or failure through assertions like `test -f ylwrap`, `test -f foo/foo.c`, `test -f foo/foo.o`, `test -f foo/foo2.c`, `test -f foo/foo2.o`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc lex'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.
- Helper functions defined inside the script are part of the oracle; bugs there can hide Automake regressions or introduce false positives.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -f ylwrap`, `test -f foo/foo.c`, `test -f foo/foo.o`, `test -f foo/foo2.c`, `test -f foo/foo2.o`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
