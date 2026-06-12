# Research: sources/automake/t/lexcpp.sh

## Purpose
Test to make sure Lex + C++ is supported. Please keep this is sync with sister test 'yaccpp.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CXX`, `AC_PROG_LEX`
- key `Makefile.am` assignments: `bin_PROGRAMS = foo bar baz qux`, `foo_SOURCES = foo.l++`, `bar_SOURCES = bar.lpp`, `baz_SOURCES = baz.ll`, `qux_SOURCES = qux.lxx`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CXX; AC_PROG_LEX.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `foo_SOURCES`, `bar_SOURCES`, `baz_SOURCES`, `qux_SOURCES`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `$FGREP ' foo.c++ ' mk`, `$FGREP ' bar.cpp ' mk`, `$FGREP ' baz.cc '  mk`, `$FGREP ' qux.cxx ' mk`.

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
- Primary success signals are shell assertions such as `$FGREP ' foo.c++ ' mk`, `$FGREP ' bar.cpp ' mk`, `$FGREP ' baz.cc '  mk`, `$FGREP ' qux.cxx ' mk`.
