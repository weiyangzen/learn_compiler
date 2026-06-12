# Research: sources/automake/t/instmany-mans.sh

## Purpose
Installing many files should not exceed the command line length limit. This is the mans sister test of 'instmany.sh', see there for details.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_CONFIG_FILES([setenv.sh:setenv.in])`, `AC_CONFIG_FILES([$subdir/Makefile])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `SUBDIRS = $subdir`, `man_MANS =`, `man3_MANS =`, `notrans_man_MANS =`, `notrans_man3_MANS =`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_CONFIG_FILES([setenv.sh:setenv.in]); AC_CONFIG_FILES([$subdir/Makefile]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `SUBDIRS`, `man_MANS`, `man3_MANS`, `notrans_man_MANS`, `notrans_man3_MANS`.
- Additional fixtures are created in the temporary tree, including `setenv.in`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE`, `$MAKE install`, `$MAKE uninstall`, `$MAKE uninstall`.
- The script decides success or failure through assertions like `test -n "$orig_INSTALL"`, `test -f "$instdir/share/man/man1/page1.1"`, `test $(find "$instdir" -type f -print | wc -l) -eq 0`, `run_make INSTALL=my-install install`, `run_make INSTALL=my-install uninstall`, `test ! -r $srcdir/$file || skip_ "cannot drop file read permissions"`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- The main risk is narrow regression coverage: behavior outside the encoded assertions is not exercised by this test.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -n "$orig_INSTALL"`, `test -f "$instdir/share/man/man1/page1.1"`, `test $(find "$instdir" -type f -print | wc -l) -eq 0`, `run_make INSTALL=my-install install`, `run_make INSTALL=my-install uninstall`, `test ! -r $srcdir/$file || skip_ "cannot drop file read permissions"`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
