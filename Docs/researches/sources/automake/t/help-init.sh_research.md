# Research: sources/automake/t/help-init.sh

## Purpose
Make sure that our grand macro 'AM_INIT_AUTOMAKE' add proper text to the configure help screen.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_INIT([$me], [1.0])`, `AM_INIT_AUTOMAKE`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_INIT([$me], [1.0]); AM_INIT_AUTOMAKE.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --help >stdout || { cat stdout; exit 1; }`.
- The script decides success or failure through assertions like `./configure --help >stdout || { cat stdout; exit 1; }`, `grep '^  --program-prefix[= ]' stdout`, `grep '^  --program-suffix[= ]' stdout`, `grep '^  --program-transform-name[= ]' stdout`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- This script leans on generated-file or configuration-time validation, which can miss build-stage regressions that only appear after `make`.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `./configure --help >stdout || { cat stdout; exit 1; }`, `grep '^  --program-prefix[= ]' stdout`, `grep '^  --program-suffix[= ]' stdout`, `grep '^  --program-transform-name[= ]' stdout`.
