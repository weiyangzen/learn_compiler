# Research: sources/automake/t/subdir-add2-pr46.sh

## Purpose
Test to make sure that adding a new directory works, even from subdirectories.  The sister test 'subdir-add-pr46.sh' makes sure it works when make is run from the top-level directory. PR automake/46 The script focuses on `SUBDIRS`, recursive configure/make generation, ordering, conditional recursion, or cleaning behavior across nested directories. It stages Autoconf inputs using macros such as `AC_CONFIG_MACRO_DIR`, `AC_OUTPUT`, `AC_CONFIG_FILES`, `AC_DEFUN`, `AC_SUBST`. On the Automake side it manipulates variables/rules including `SUBDIRS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_CONFIG_MACRO_DIR`, `AC_OUTPUT`, `AC_CONFIG_FILES`, `AC_DEFUN`, `AC_SUBST`.
- Important Automake variables or rule knobs: `SUBDIRS`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.

## Integration Points
- Autoconf integration is driven through `AC_CONFIG_MACRO_DIR`, `AC_OUTPUT`, `AC_CONFIG_FILES`, `AC_DEFUN`, `AC_SUBST`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUBDIRS`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `grep '^SUBDIRS = *maude *$' sub/Makefile.in`; `grep '^SUBDIRS = *maude *$' sub/Makefile`; `test -f maude/Makefile`; `test -f sub/maude/Makefile`; `grep '^GREPME =' $d/Makefile$ext`.
