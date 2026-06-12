# Research: sources/automake/t/hdr-vars-defined-once.sh

## Purpose
Test to make sure header vars defined only once when including. Report from Marcus G. Daniels.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_OUTPUT`
- explicit make targets/rules: `test-distcommon`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_OUTPUT.
- It then writes `Makefile.am` that defines helper targets like `test-distcommon`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE test-distcommon`, `$MAKE distdir`.
- The script decides success or failure through assertions like `test $(grep -c '^srcdir' Makefile.in) -eq 1`, `grep "$id" $distdir/Will_Be_Included_In_Makefile`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test $(grep -c '^srcdir' Makefile.in) -eq 1`, `grep "$id" $distdir/Will_Be_Included_In_Makefile`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
