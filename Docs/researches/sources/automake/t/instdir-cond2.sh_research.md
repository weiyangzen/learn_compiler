# Research: sources/automake/t/instdir-cond2.sh

## Purpose
Check against automake bug#10997: directories holding only conditionally-installed files should not be created unconditionally. FIXME: this test tries to check that the above also hold for the FIXME: "installdirs" target, but that doesn't currently work :-( FIXME: So this test is still xfailing. See sister test 'instdir-cond.sh' for the succeeding part.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_CONDITIONAL([ENABLE_FOO], [false])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `pkglibexec_SCRIPTS =`, `pkgdata_DATA = foo`, `pkglibexec_SCRIPTS += bar`
- Automake conditionals present in `Makefile.am`: `if ENABLE_FOO`, `endif`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_CONDITIONAL([ENABLE_FOO], [false]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `pkglibexec_SCRIPTS`, `pkgdata_DATA`, `pkglibexec_SCRIPTS +`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$(pwd)/inst"`.
- The generated rules are executed through `$MAKE installdirs`.
- The script decides success or failure through assertions like `test ! -e inst || { find inst; exit 1; }`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test ! -e inst || { find inst; exit 1; }`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
