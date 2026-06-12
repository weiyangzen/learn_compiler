# Research: sources/automake/t/gnits2.sh

## Purpose
Test to ensure std-options checking is correct.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AC_OUTPUT`
- key `Makefile.am` assignments: `AUTOMAKE_OPTIONS = gnits`, `noinst_PROGRAMS = fubar2`, `bin_PROGRAMS = fubar sub/fine`, `nobase_bin_PROGRAMS = sub/fubar3`, `fubar_SOURCES = fubar.c`, `fubar2_SOURCES = fubar.c`, `sub_fubar3_SOURCES = fubar.c`, `sub_fine_SOURCES = fine.c`, `bin_SCRIPTS = sub/scriptok.sh sub/scriptnok.sh`
- explicit make targets/rules: `grep-stderr`, `test-install`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AUTOMAKE_OPTIONS`, `noinst_PROGRAMS`, `bin_PROGRAMS`, `nobase_bin_PROGRAMS`, `fubar_SOURCES`, `fubar2_SOURCES` and defines helper targets like `grep-stderr`, `test-install`.
- Additional fixtures are created in the temporary tree, including `fubar.c`, `fine.c`, `sub/scriptok.sh`, `sub/scriptnok.sh`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE all`, `$MAKE test-install`, `run_make -e $status -E -- -k installcheck`, `$MAKE grep-stderr`.
- The script decides success or failure through assertions like `grep README-alpha Makefile.in && exit 1`, `run_make -e $status -E -- -k installcheck`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc native'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `grep README-alpha Makefile.in && exit 1`, `run_make -e $status -E -- -k installcheck`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
