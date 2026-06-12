# Research: sources/automake/t/gnits3.sh

## Purpose
Check that AM_INSTALLCHECK_STD_OPTIONS_EXEMPT works.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AUTOMAKE_OPTIONS = gnits`, `nobase_bin_PROGRAMS = nok sub/nok`, `nok_SOURCES = nok.c`, `sub_nok_SOURCES = nok.c`, `nobase_bin_SCRIPTS = nok.sh sub/nok.sh`, `AM_INSTALLCHECK_STD_OPTIONS_EXEMPT = nok$(EXEEXT) nok.sh`, `AM_INSTALLCHECK_STD_OPTIONS_EXEMPT += sub/nok$(EXEEXT) sub/nok.sh`
- explicit make targets/rules: `grep-stderr`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AUTOMAKE_OPTIONS`, `nobase_bin_PROGRAMS`, `nok_SOURCES`, `sub_nok_SOURCES`, `nobase_bin_SCRIPTS`, `AM_INSTALLCHECK_STD_OPTIONS_EXEMPT` and defines helper targets like `grep-stderr`.
- Additional fixtures are created in the temporary tree, including `nok.c`, `nok.sh`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE`, `$MAKE install`, `$MAKE installcheck && exit 1`, `run_make -e $status -E -- -k installcheck`.
- The script decides success or failure through assertions like `$MAKE installcheck && exit 1`, `run_make -e $status -E -- -k installcheck`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `cc`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `$MAKE installcheck && exit 1`, `run_make -e $status -E -- -k installcheck`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- Runtime behavior is checked directly through commands like `./config.status  # Don't rely on the rebuild rules (they need GNU make).`.
