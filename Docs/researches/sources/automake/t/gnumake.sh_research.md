# Research: sources/automake/t/gnumake.sh

## Purpose
Automake should not assume that make files are called Makefile. Report from Braden McDaniel.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_CONFIG_FILES([sub/GNUmakefile])`, `AC_OUTPUT`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_CONFIG_FILES([sub/GNUmakefile]); AC_OUTPUT.
- Additional fixtures are created in the temporary tree, including `sub/GNUmakefile.am`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE distcheck`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `GNUmake`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
