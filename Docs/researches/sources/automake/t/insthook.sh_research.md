# Research: sources/automake/t/insthook.sh

## Purpose
Make sure the install-exec-hook example we give in the manual works.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_LN_S`, `AC_OUTPUT`
- key `Makefile.am` assignments: `dist_bin_SCRIPTS = foo`
- explicit make targets/rules: `install-exec-hook`, `installcheck-local`, `uninstall-hook`, `install-hook`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_LN_S; AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `dist_bin_SCRIPTS` and defines helper targets like `install-exec-hook`, `installcheck-local`, `uninstall-hook`, `install-hook`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`, `./configure "--bindir=$(pwd)/bin"`.
- The generated rules are executed through `$MAKE distcheck`, `$MAKE install`, `run_make VERSION=2.0 install`.
- The script decides success or failure through assertions like `test -f ok`, `run_make VERSION=2.0 install`, `test $(cat bin/foo-1.0) = a`, `test $(cat bin/foo-2.0) = b`, `test $(cat bin/foo)     = b`, `AUTOMAKE_fails`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -f ok`, `run_make VERSION=2.0 install`, `test $(cat bin/foo-1.0) = a`, `test $(cat bin/foo-2.0) = b`, `test $(cat bin/foo)     = b`, `AUTOMAKE_fails`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
