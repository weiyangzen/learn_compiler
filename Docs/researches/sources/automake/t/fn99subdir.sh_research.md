# Research: sources/automake/t/fn99subdir.sh

## Purpose
PR 507: Check the filename-length-max=99 option in conjunction with AC_CONFIG_SUBDIRS.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_CONFIG_SUBDIRS([$subdirname])`, `AC_OUTPUT`, `AC_INIT([$subdirname], [1.0])`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES([Makefile])`
- key `Makefile.am` assignments: `AUTOMAKE_OPTIONS = filename-length-max=99`, `SUBDIRS = $subdirname`, `EXTRA_DIST = 12345678`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_CONFIG_SUBDIRS([$subdirname]); AC_OUTPUT; AC_INIT([$subdirname], [1.0]); AM_INIT_AUTOMAKE; AC_CONFIG_FILES([Makefile]).
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `AUTOMAKE_OPTIONS`, `SUBDIRS`, `EXTRA_DIST`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `$MAKE distcheck`, `run_make -E -e FAIL dist`.
- The script decides success or failure through assertions like `mkdir -p 12345678 && cd 12345678 && touch x || exit 1`, `run_make -E -e FAIL dist`, `grep 'filenames are too long' stderr`, `test 1 -eq $(grep -c 12345678 stderr)`.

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
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `mkdir -p 12345678 && cd 12345678 && touch x || exit 1`, `run_make -E -e FAIL dist`, `grep 'filenames are too long' stderr`, `test 1 -eq $(grep -c 12345678 stderr)`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
