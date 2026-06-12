# Research: sources/automake/t/extra-deps-lt.sh

## Purpose
Test EXTRA_*_DEPENDENCIES, libtool version; see 'extra-deps.sh' for non-libtool variant.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_SUBST([deps], [bardep])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `noinst_LTLIBRARIES = libfoo.la`, `EXTRA_libfoo_la_DEPENDENCIES = libfoodep`, `CLEANFILES = libfoodep`, `bin_PROGRAMS = bar`, `bar_LDADD = libfoo.la`, `EXTRA_bar_DEPENDENCIES = $(deps)`, `EXTRA_DIST = bardep`
- explicit make targets/rules: `libfoodep`, `.PHONY`, `bar-has-been-updated`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AM_PROG_AR; AC_PROG_LIBTOOL; AC_SUBST([deps], [bardep]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `noinst_LTLIBRARIES`, `EXTRA_libfoo_la_DEPENDENCIES`, `CLEANFILES`, `bin_PROGRAMS`, `bar_LDADD`, `EXTRA_bar_DEPENDENCIES` and defines helper targets like `libfoodep`, `.PHONY`, `bar-has-been-updated`.
- Additional fixtures are created in the temporary tree, including `libfoo.c`, `bar.c`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure`.
- The generated rules are executed through `run_make -O`, `$MAKE && exit 1`, `$MAKE`, `$MAKE`.
- The script decides success or failure through assertions like `run_make -O`, `grep 'making libfoodep' stdout`, `$MAKE && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `'cc libtoolize'`
- Autotools helpers such as `aclocal`, `automake`, and/or `autoconf` invoked by the script
- generated `configure` script and the Autoconf cache/environment it uses
- a working `make` implementation plus generated `Makefile.in`/`Makefile` outputs

## Integration Points
- Integrates with Automake through the generated `configure.ac`, so the listed Autoconf/Automake macros are part of the contract being validated.
- Integrates with `Makefile.in`/`Makefile` generation by checking how Automake expands the `Makefile.am` assignments, primaries, and helper rules encoded in the test.
- Touches Automake distribution machinery, so regressions here affect archive contents, VPATH handling, or `distcheck` reproducibility.

## Risks
- The scenario is gated by external tool availability via `required=`, so missing or version-skewed tools can skip coverage or alter failure modes.
- Timestamp-sensitive checks depend on detectable mtime changes and can be flaky on coarse-grained or heavily loaded filesystems.
- Several assertions depend on textual matches against generated output, so harmless formatting changes can trigger failures.
- `distcheck` spans build, install, uninstall, and distribution validation, so failures can reflect environment or packaging issues beyond the immediate feature.

## Test/Build Signals
- Autotools generation is healthy only if `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF` complete without triggering harness failure paths.
- Primary success signals are shell assertions such as `run_make -O`, `grep 'making libfoodep' stdout`, `$MAKE && exit 1`.
- Successful `make` or `run_make` invocations show that Automake emitted usable rules for the encoded scenario.
- A passing `distcheck` is the strongest end-to-end signal because it rebuilds, installs, uninstalls, and checks distribution hygiene.
