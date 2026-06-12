# Research: sources/automake/t/instmany-python.sh

## Purpose
Installing many files should not exceed the command line length limit. This is the python sister test of 'instmany.sh', see there for details.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AM_PATH_PYTHON`, `AC_CONFIG_FILES([setenv.sh:setenv.in])`, `AC_CONFIG_FILES([$subdir/Makefile])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `SUBDIRS = $subdir`, `python_PYTHON =`, `nobase_python_PYTHON =`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AM_PATH_PYTHON; AC_CONFIG_FILES([setenv.sh:setenv.in]); AC_CONFIG_FILES([$subdir/Makefile]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `SUBDIRS`, `python_PYTHON`, `nobase_python_PYTHON`.
- Additional fixtures are created in the temporary tree, including `setenv.in`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- The generated rules are executed through `$MAKE`, `run_make install PYTHON_PREFIX="$instdir"`, `run_make uninstall PYTHON_PREFIX="$instdir"`, `run_make uninstall PYTHON_PREFIX="$instdir"`.
- The script decides success or failure through assertions like `test -n "$orig_INSTALL"`, `run_make install PYTHON_PREFIX="$instdir"`, `test -n "$(find "$instdir" -name python1.py)"`, `run_make uninstall PYTHON_PREFIX="$instdir"`, `test $(find "$instdir" -type f -print | wc -l) -eq 0`, `run_make INSTALL=my-install PYTHON_PREFIX="$instdir" install`, ....

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'python'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches install-time behavior, tying the script to Automake install rules, destination layout, or the `install-sh` helper.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `test -n "$orig_INSTALL"`, `run_make install PYTHON_PREFIX="$instdir"`, `test -n "$(find "$instdir" -name python1.py)"`, `run_make uninstall PYTHON_PREFIX="$instdir"`, `test $(find "$instdir" -type f -print | wc -l) -eq 0`, `run_make INSTALL=my-install PYTHON_PREFIX="$instdir" install`, ....
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
