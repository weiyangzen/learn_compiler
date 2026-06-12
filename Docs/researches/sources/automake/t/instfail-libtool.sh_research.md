# Research: sources/automake/t/instfail-libtool.sh

## Purpose
The install rule should honor failures of the install program. Some of these are already caught by 'instmany.sh'. This is the libtool sister test of 'instfail.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`
- key `Makefile.am` assignments: `bin_PROGRAMS = prog1 prog2 prog3`, `nobase_bin_PROGRAMS = progn1 progn2 progn3`, `lib_LTLIBRARIES = liblt1.la liblt2.la liblt3.la`, `nobase_lib_LTLIBRARIES = libltn1.la libltn2.la libltn3.la`
- explicit make targets/rules: `unreadable-prog`, `readable-prog`, `unreadable-progn`, `readable-progn`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_PROG_AR; AC_PROG_LIBTOOL; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `nobase_bin_PROGRAMS`, `lib_LTLIBRARIES`, `nobase_lib_LTLIBRARIES` and defines helper targets like `unreadable-prog`, `readable-prog`, `unreadable-progn`, `readable-progn`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$instdir"`.
- The generated rules are executed through `$MAKE`, `$MAKE install`, `$MAKE uninstall`, `$MAKE install-exec && exit 1`.
- The script decides success or failure through assertions like `test ! -r $file || skip_ "cannot drop file read permissions"`, `$MAKE install-exec && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc libtool libtoolize'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test ! -r $file || skip_ "cannot drop file read permissions"`, `$MAKE install-exec && exit 1`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
