# Research: sources/automake/t/init2.sh

## Purpose
Make sure we give a sensible error message when AM_INIT_AUTOMAKE contains junk.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_INIT([init2], [1.0])`, `AM_INIT_AUTOMAKE([nosuchoption])`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_INIT([init2], [1.0]); AM_INIT_AUTOMAKE([nosuchoption]).
- Those inputs are translated into generated build files through `$ACLOCAL`.
- The script decides success or failure through assertions like `AUTOMAKE_fails`, `grep 'nosuchoption.*recognized' stderr`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `AUTOMAKE_fails`, `grep 'nosuchoption.*recognized' stderr`.
