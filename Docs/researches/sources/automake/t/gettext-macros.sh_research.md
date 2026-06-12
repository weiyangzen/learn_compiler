# Research: sources/automake/t/gettext-macros.sh

## Purpose
Try to find the gettext '.m4' files and make them easily accessed to the test cases requiring them. See also automake bug#9807.

## Important APIs/Data Structures
- local shell functions: `extract_program_version()`
- embedded `configure.ac` program: `AC_INIT([foo], [1.0])`, `AC_PROG_CC`, `AM_GNU_GETTEXT([external])`, `AM_GNU_GETTEXT_VERSION([$autopoint_version])`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_INIT([foo], [1.0]); AC_PROG_CC; AM_GNU_GETTEXT([external]); AM_GNU_GETTEXT_VERSION([$autopoint_version]).
- Additional fixtures are created in the temporary tree, including `get.sh`, `get.sh`.
- Those inputs are translated into generated build files through `$ACLOCAL`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Also exercises language- or subsystem-specific backends, so the observed behavior depends on the matching Automake code path and external toolchain.

## Risks
- Helper functions defined inside the script are part of the oracle; bugs there can hide Automake regressions or introduce false positives.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL` complete without triggering harness failure paths.
