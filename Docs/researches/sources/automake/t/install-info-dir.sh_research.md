# Research: sources/automake/t/install-info-dir.sh

## Purpose
Checks on the 'install-info' target. Details about the individual checks' purposes and motivations are inlined, below. FIXME: this test is a good candidate for a conversion to TAP, FIXME: and could be merged with 'txinfo27.sh'.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_OUTPUT`
- key `Makefile.am` assignments: `info_TEXINFOS = foo.texi`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `info_TEXINFOS`.
- Additional fixtures are created in the temporary tree, including `foo.texi`, `bin/install-info`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$cwd/$instdir" --infodir="$cwd/$instdir/info"`.
- The generated rules are executed through `$MAKE info`, `$MAKE install-info`, `$MAKE uninstall`, `$MAKE DESTDIR="$cwd/$destdir" install-info`.
- The script decides success or failure through assertions like `test -f foo.info`, `test -f $instdir/info/foo.info`, `$FGREP 'Does nothing at all, but has a nice name' $instdir/info/dir`, `test ! -e $instdir/info/foo.info`, `$FGREP 'but has a nice name' $instdir/info/dir && exit 1`, `test -f "$dir"/foo.info`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `makeinfo`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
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
- Primary success signals are shell assertions such as `test -f foo.info`, `test -f $instdir/info/foo.info`, `$FGREP 'Does nothing at all, but has a nice name' $instdir/info/dir`, `test ! -e $instdir/info/foo.info`, `$FGREP 'but has a nice name' $instdir/info/dir && exit 1`, `test -f "$dir"/foo.info`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
