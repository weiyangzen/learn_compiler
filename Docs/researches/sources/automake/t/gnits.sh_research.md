# Research: sources/automake/t/gnits.sh

## Purpose
Test to ensure --gnits version checking is correct.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_INIT([$me], [3.5.3.2])`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES(Makefile)`
- key `Makefile.am` assignments: `pkgdata_DATA =`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_INIT([$me], [3.5.3.2]); AM_INIT_AUTOMAKE; AC_CONFIG_FILES(Makefile).
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `pkgdata_DATA`.
- Those inputs are translated into generated build files through `$ACLOCAL`.
- The script decides success or failure through assertions like `AUTOMAKE_fails --gnits`, `grep 'configure.ac:.*3\.5\.3\.2' stderr`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `AUTOMAKE_fails --gnits`, `grep 'configure.ac:.*3\.5\.3\.2' stderr`.
