# Research: sources/automake/t/instdir-no-empty.sh

## Purpose
An empty "foo_PRIMARY" declaration should *not* cause "make install" to create directory $(foodir).  See automake bug#10997 and bug#11030.

## Important APIs/Data Structures
- local shell functions: `doinst()`
- embedded `configure.ac` program: `AC_SUBST([CC], [whatever])`, `AC_SUBST([JAVAC], [whatever])`, `AM_PATH_PYTHON(,,:)`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AUTOMAKE_OPTIONS = no-dependencies`, `mydir = $(prefix)/my`, `myexecdir = $(prefix)/myexec`, `javadir = $(prefix)/java`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_SUBST([CC], [whatever]); AC_SUBST([JAVAC], [whatever]); AM_PATH_PYTHON(,,:); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AUTOMAKE_OPTIONS`, `mydir`, `myexecdir`, `javadir`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$cwd/inst"`, `./configure --prefix="/usr/local"`.
- The generated rules are executed through `run_make install install-pdf install-ps install-dvi ${1+"$@"}`, `$MAKE uninstall`, `$MAKE uninstall`.
- The script decides success or failure through assertions like `grep '^oldinclude_HEADERS =' Makefile.am \`, `run_make install install-pdf install-ps install-dvi ${1+"$@"}`, `test ! -e inst || { find inst; exit 1; }`, `test -f inst/bin/foo.sh`, `test ! -e dest || { find dest; exit 1; }`, `test -f dest/usr/local/bin/foo.sh`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'makeinfo tex texi2dvi dvips'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- Helper functions defined inside the script are part of the oracle; bugs there can hide Automake regressions or introduce false positives.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep '^oldinclude_HEADERS =' Makefile.am \`, `run_make install install-pdf install-ps install-dvi ${1+"$@"}`, `test ! -e inst || { find inst; exit 1; }`, `test -f inst/bin/foo.sh`, `test ! -e dest || { find dest; exit 1; }`, `test -f dest/usr/local/bin/foo.sh`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
