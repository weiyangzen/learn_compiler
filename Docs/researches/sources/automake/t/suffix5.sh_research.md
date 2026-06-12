# Research: sources/automake/t/suffix5.sh

## Purpose
Test to make sure Automake include libtool objects resulting from user-defined implicit rules. Based on a report from Arkadiusz Miskiewicz <misiek@pld.ORG.PL>. The script probes custom suffix transformations, object renaming, or suffix-driven source discovery in generated make rules. It stages Autoconf inputs using macros such as `AC_SUBST`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `libfoo_la_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_SUBST`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `libfoo_la_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`, `autoconf`, the generated `configure` script, `make`.
- Libtool integration is in scope, either via a real libtool setup or a stubbed macro to trigger Automake's libtool branches.

## Integration Points
- Autoconf integration is driven through `AC_SUBST`, `AM_PROG_AR`, `AC_PROG_LIBTOOL`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `libfoo_la_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- The scenario relies on external tool behavior such as `strip`, compiler suffix handling, or make suffix rules, which may vary by environment.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- `make distcheck` is used, which is a stronger packaging/installability signal than a plain build.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `grep '^=GREP=ME=$$' foo.lo`; `grep 'foo\.k$$' foo.lo`; `grep '_OBJECTS.*foo\.lo' Makefile.in`.
