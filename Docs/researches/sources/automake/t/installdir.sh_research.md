# Research: sources/automake/t/installdir.sh

## Purpose
Test for PR 203. See also automake bug#11030.

## Important APIs/Data Structures
- key `Makefile.am` assignments: `foodir = $(datadir)/$(distdir)`
- explicit make targets/rules: `installdirs-local`, `install-data-hook`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `foodir` and defines helper targets like `installdirs-local`, `install-data-hook`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure --prefix="$cwd/inst"`, `./configure --prefix=/foo`.
- The generated rules are executed through `$MAKE installdirs`, `$MAKE install`, `$MAKE installdirs DESTDIR="$cwd/dest"`, `$MAKE install DESTDIR="$cwd/dest"`.
- The script decides success or failure through assertions like `test $(grep -c installdirs-local Makefile.in) -eq 4`, `test -d inst/share/$me-1.0`, `test -d dest/foo/share/$me-1.0`.

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test $(grep -c installdirs-local Makefile.in) -eq 4`, `test -d inst/share/$me-1.0`, `test -d dest/foo/share/$me-1.0`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
