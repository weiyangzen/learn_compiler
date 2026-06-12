# Research: sources/automake/t/subpkg-yacc.sh

## Purpose
Check that ylwrap is installed properly, and $(YLWRAP) us defined properly, when a subpackage is involved. The script covers nested packages or auxiliary macro/configure interactions across package boundaries. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_CONFIG_SUBDIRS`, `AC_OUTPUT`, `AC_INIT`, `AM_INIT_AUTOMAKE`. On the Automake side it manipulates variables/rules including `SUBDIRS`, `bin_PROGRAMS`, `liblib_a_SOURCES`, `EXTRA_liblib_a_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_CONFIG_SUBDIRS`, `AC_OUTPUT`, `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_PROG_RANLIB`, `AC_PROG_YACC`, `AM_PROG_AR`, `AC_CONFIG_HEADERS`, `AC_CONFIG_FILES`.
- Important Automake variables or rule knobs: `SUBDIRS`, `bin_PROGRAMS`, `liblib_a_SOURCES`, `EXTRA_liblib_a_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, `autoheader`, the generated `configure` script, `make`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_CONFIG_SUBDIRS`, `AC_OUTPUT`, `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_PROG_RANLIB`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUBDIRS`, `bin_PROGRAMS`, `liblib_a_SOURCES`, `EXTRA_liblib_a_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- `make distcheck` is used, which is a stronger packaging/installability signal than a plain build.
- Representative assertions in this script include `test -d $(top_distdir)`; `test -d $(distdir)`; `test -f $(top_distdir)/MU.c`; `test ! -f $(distdir)/MU.c`; `test -f $(distdir)/$$name.$$suf || exit 1; \`.
