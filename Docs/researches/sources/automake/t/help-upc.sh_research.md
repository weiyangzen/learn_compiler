# Research: sources/automake/t/help-upc.sh

## Purpose
Make sure that our macro 'AM_PROG_UPC' adds proper text to the configure help screen.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_INIT([$me], [1.0])`, `AM_PROG_UPC`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_INIT([$me], [1.0]); AM_PROG_UPC.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOCONF`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOCONF` complete without triggering harness failure paths.
