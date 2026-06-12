# Research: sources/automake/t/instfail.sh

## Purpose
The install rule should honor failures of the install program. Some of these are already caught by 'instmany.sh'. This test has a few sister tests, for java, info, libtool.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AM_PATH_LISPDIR`, `AC_OUTPUT`
- key `Makefile.am` assignments: `bin_PROGRAMS = prog1 prog2 prog3`, `nobase_bin_PROGRAMS = progn1 progn2 progn3`, `lisp_LISP = lisp1.el lisp2.el lisp3.el`, `nobase_lisp_LISP = lispn1.el lispn2.el lispn3.el`, `lib_LIBRARIES = lib1.a lib2.a lib3.a`, `nobase_lib_LIBRARIES = libn1.a libn2.a libn3.a`
- explicit make targets/rules: `unreadable-prog`, `readable-prog`, `unreadable-progn`, `readable-progn`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AM_PROG_AR; AC_PROG_RANLIB; AM_PATH_LISPDIR; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `bin_PROGRAMS`, `nobase_bin_PROGRAMS`, `lisp_LISP`, `nobase_lisp_LISP`, `lib_LIBRARIES`, `nobase_lib_LIBRARIES` and defines helper targets like `unreadable-prog`, `readable-prog`, `unreadable-progn`, `readable-progn`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$instdir"`.
- The generated rules are executed through `$MAKE`, `$MAKE install`, `$MAKE uninstall`, `$MAKE install-exec && exit 1`.
- The script decides success or failure through assertions like `test ! -r $file || skip_ "cannot drop file read permissions"`, `$MAKE install-exec && exit 1`, `$MAKE install-data && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `cc`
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

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test ! -r $file || skip_ "cannot drop file read permissions"`, `$MAKE install-exec && exit 1`, `$MAKE install-data && exit 1`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
