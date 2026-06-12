# Research: sources/automake/t/lex-depend-grep.sh

## Purpose
Test to make sure dependencies for Lex and C/C++ does not break in obvious ways.  See PR automake/6, and related semantic tests 'lex-depend.sh' and 'lex-depend-cxx.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_PROG_CXX`, `AM_PROG_LEX`
- key `Makefile.am` assignments: `bin_PROGRAMS = zoo foo`, `zoo_SOURCES = joe.ll`, `foo_SOURCES = moe.l`, `noinst_PROGRAMS = zardoz`, `zardoz_SOURCES = _0.l _1.ll _2.lxx _3.l++ _4.lpp`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_PROG_CXX; AM_PROG_LEX.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `zoo_SOURCES`, `foo_SOURCES`, `noinst_PROGRAMS`, `zardoz_SOURCES`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `$EGREP '([mj]oe|_[01234]|include|\.P)' Makefile.in # For debugging.`, `$EGREP '\$\(DEPDIR\)/'"$x"'\.Po( |$)' Makefile.in`.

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
- Primary success signals are shell assertions such as `$EGREP '([mj]oe|_[01234]|include|\.P)' Makefile.in # For debugging.`, `$EGREP '\$\(DEPDIR\)/'"$x"'\.Po( |$)' Makefile.in`.
