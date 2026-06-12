# Research: sources/automake/t/lex-multiple.sh

## Purpose
Check that we can build a program using several lexers at once (assuming Flex is used).  That is a little tricky, but possible. See: <https://lists.gnu.org/archive/html/automake/2010-10/msg00081.html> <https://lists.gnu.org/archive/html/automake/2009-03/msg00061.html>

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_PROG_LEX`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AM_LFLAGS = --never-interactive`, `bin_PROGRAMS = zardoz`, `zardoz_SOURCES = main.c`, `noinst_LIBRARIES = liblex.a liblex-foo.a liblex-bar.a`, `zardoz_LDADD = $(noinst_LIBRARIES)`, `liblex_a_SOURCES = 0.l`, `liblex_foo_a_LFLAGS = -Pfoo -olex.yy.c`, `liblex_foo_a_SOURCES = a.l`, `liblex_bar_a_LFLAGS = -Pbar_ -olex.yy.c`, `liblex_bar_a_SOURCES = b.l`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_PROG_LEX; AM_PROG_AR; AC_PROG_RANLIB; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AM_LFLAGS`, `bin_PROGRAMS`, `zardoz_SOURCES`, `noinst_LIBRARIES`, `zardoz_LDADD`, `liblex_a_SOURCES`.
- Additional fixtures are created in the temporary tree, including `main.c`, `0.l`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE`.
- The script decides success or failure through assertions like `echo BAR | ./zardoz --foo && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc flex'`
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
- Primary success signals are shell assertions such as `echo BAR | ./zardoz --foo && exit 1`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
