# Research: sources/automake/t/lex-clean-cxx.sh

## Purpose
Check that C++ source files derived from non-distributed Lex sources are cleaned by "make clean", while C++ source files derived from distributed Lex sources are cleaned by "make maintainer-clean". See also sister test 'lex-clean.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CXX`, `AC_PROG_LEX`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `bin_PROGRAMS = foo bar baz qux`, `foo_SOURCES = mainfoo.cc parsefoo.lxx`, `bar_SOURCES = mainbar.cpp parsebar.ll`, `bar_LFLAGS = $(AM_LFLAGS)`, `baz_SOURCES = mainbaz.c++`, `nodist_baz_SOURCES = parsebaz.l++`, `qux_SOURCES = mainqux.cxx`, `nodist_qux_SOURCES = parsequx.lpp`, `qux_LFLAGS = $(AM_LFLAGS)`, `CLEANFILES = parsebaz.l++ parsequx.lpp`, `LDADD = $(LEXLIB)`
- explicit make targets/rules: `parsebaz.l++ parsequx.lpp`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CXX; AC_PROG_LEX; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `bin_PROGRAMS`, `foo_SOURCES`, `bar_SOURCES`, `bar_LFLAGS`, `baz_SOURCES` and defines helper targets like `parsebaz.l++ parsequx.lpp`.
- Additional fixtures are created in the temporary tree, including `parsefoo.lxx`, `mainfoo.cc`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE`, `$MAKE $target`, `$MAKE maintainer-clean`.
- The script decides success or failure through assertions like `test -f parsefoo.cxx`, `test -f bar-parsebar.cc`, `test -f parsebaz.l++`, `test -f parsebaz.c++`, `test -f parsequx.lpp`, `test -f qux-parsequx.cpp`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'c++ lex'`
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

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -f parsefoo.cxx`, `test -f bar-parsebar.cc`, `test -f parsebaz.l++`, `test -f parsebaz.c++`, `test -f parsequx.lpp`, `test -f qux-parsequx.cpp`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- Runtime behavior is checked directly through commands like `./config.status # re-create Makefile`.
