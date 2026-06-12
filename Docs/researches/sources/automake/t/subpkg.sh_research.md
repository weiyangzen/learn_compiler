# Research: sources/automake/t/subpkg.sh

## Purpose
Check subpackage handling. The script covers nested packages or auxiliary macro/configure interactions across package boundaries. It stages Autoconf inputs using macros such as `AC_DEFUN`, `AC_PROG_CC`, `AC_OUTPUT`, `AC_CONFIG_MACRO_DIR`, `AC_CONFIG_SUBDIRS`. On the Automake side it manipulates variables/rules including `SUBDIRS`, `bin_PROGRAMS`, `liblib_a_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_DEFUN`, `AC_PROG_CC`, `AC_OUTPUT`, `AC_CONFIG_MACRO_DIR`, `AC_CONFIG_SUBDIRS`, `AC_INIT`, `AM_INIT_AUTOMAKE`, `AM_PROG_AR`, `AC_PROG_RANLIB`, `AC_CONFIG_HEADERS`.
- Important Automake variables or rule knobs: `SUBDIRS`, `bin_PROGRAMS`, `liblib_a_SOURCES`.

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
- Autoconf integration is driven through `AC_DEFUN`, `AC_PROG_CC`, `AC_OUTPUT`, `AC_CONFIG_MACRO_DIR`, `AC_CONFIG_SUBDIRS`, `AC_INIT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUBDIRS`, `bin_PROGRAMS`, `liblib_a_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- `make distcheck` is used, which is a stronger packaging/installability signal than a plain build.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `test -f $(distdir)/LDADD.c`; `test -f $(top_distdir)/LDADD.c`; `test ! -f $(distdir)/LDADD.c`; `test -f $(top_distdir)/LDADD.c`; `test -f $(distdir)/src/x.c`.
