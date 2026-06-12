# Research: sources/automake/t/suffix.sh

## Purpose
Make sure proper suffix rules for C compilation are produced, and only once. See also related test 'suffix2.sh'. The script probes custom suffix transformations, object renaming, or suffix-driven source discovery in generated make rules. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_PROG_RANLIB`, `AM_PROG_AR`. On the Automake side it manipulates variables/rules including `noinst_PROGRAMS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_PROG_RANLIB`, `AM_PROG_AR`.
- Important Automake variables or rule knobs: `noinst_PROGRAMS`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_PROG_RANLIB`, `AM_PROG_AR`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `noinst_PROGRAMS`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- The scenario relies on external tool behavior such as `strip`, compiler suffix handling, or make suffix rules, which may vary by environment.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `grep '^ *\.c' Makefile.in # For debugging.`; `test $(grep -c '^\.c\.o:' Makefile.in) -eq 1`; `test $(grep -c '^\.c\.obj:' Makefile.in) -eq 1`; `grep '^ *\.c' Makefile.in # For debugging.`; `test $(grep -c '^\.c\.o:' Makefile.in) -eq 1`.
