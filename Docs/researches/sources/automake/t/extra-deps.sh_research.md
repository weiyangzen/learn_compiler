# Research: sources/automake/t/extra-deps.sh

## Purpose
Test EXTRA_*_DEPENDENCIES.  See 'extra-deps-lt.sh' for libtool variant.

## Important APIs/Data Structures
- embedded `configure.ac` program: `AC_PROG_CC`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AC_SUBST([deps], [bardep])`, `AM_CONDITIONAL([COND], [test -n "$cond"])`, `AC_OUTPUT`
- key `Makefile.am` assignments: `noinst_LIBRARIES = libfoo.a`, `EXTRA_libfoo_a_DEPENDENCIES = libfoodep`, `CLEANFILES = libfoodep`, `bin_PROGRAMS = foo bar`, `EXTRA_foo_DEPENDENCIES = foodep`, `EXTRA_foo_DEPENDENCIES += foodep2`, `bar_LDADD = libfoo.a`, `EXTRA_bar_DEPENDENCIES = $(deps)`, `EXTRA_DIST = foodep bardep`
- explicit make targets/rules: `libfoodep`, `.PHONY`, `bar-has-been-updated`
- Automake conditionals present in `Makefile.am`: `if COND`, `endif`

## Control Flow
- The script starts by sourcing `test-init.sh`, then uses the harness to build an isolated regression or feature check around Automake-generated files.
- It writes a synthetic `configure.ac` that enables the scenario under test: AC_PROG_CC; AM_PROG_AR; AC_PROG_RANLIB; AC_SUBST([deps], [bardep]); AM_CONDITIONAL([COND], [test -n "$cond"]); AC_OUTPUT.
- It then writes `Makefile.am` that declares `Makefile.am` variables such as `noinst_LIBRARIES`, `EXTRA_libfoo_a_DEPENDENCIES`, `CLEANFILES`, `bin_PROGRAMS`, `EXTRA_foo_DEPENDENCIES`, `EXTRA_foo_DEPENDENCIES +` and defines helper targets like `libfoodep`, `.PHONY`, `bar-has-been-updated`.
- Additional fixtures are created in the temporary tree, including `libfoo.c`, `foo.c`, `bar.c`.
- Those inputs are translated into generated build files through `$ACLOCAL`, `$AUTOMAKE`, `$AUTOCONF`.
- Configuration is exercised with command lines such as `./configure cond=yes`.
- The generated rules are executed through `run_make -O`, `$MAKE && exit 1`, `$MAKE && exit 1`, `$MAKE && exit 1`.
- The script decides success or failure through assertions like `run_make -O`, `grep 'making libfoodep' stdout`, `$MAKE && exit 1`.

## Dependencies
- `test-init.sh` harness bootstrap
- runtime prerequisites declared via `required=`: `cc`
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
