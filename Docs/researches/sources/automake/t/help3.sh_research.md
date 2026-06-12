# Research: sources/automake/t/help3.sh

## Purpose
Make sure --help and --version takes precedence over other options.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_INIT([$me], [1.0])`, `AC_CONFIG_AUX_DIR([.]) dnl prevent automake from looking into '..'`, `AM_INIT_AUTOMAKE([foreign])`, `AC_CONFIG_FILES([Makefile])`
- key `Makefile.am` assignments: `pkgdata_DATA =`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_INIT([$me], [1.0]); AC_CONFIG_AUX_DIR([.]) dnl prevent automake from looking into '..'; AM_INIT_AUTOMAKE([foreign]); AC_CONFIG_FILES([Makefile]).
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `pkgdata_DATA`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`.
- The script decides success or failure through assertions like `test ! -e foo.m4`, `test -f foo.m4`, `test ! -e install-sh`, `test -f install-sh`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test ! -e foo.m4`, `test -f foo.m4`, `test ! -e install-sh`, `test -f install-sh`.
