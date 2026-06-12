# Research: sources/automake/t/suffix-custom-pr14441.sh

## Purpose
Test for bug#14441: the same user-defined suffix being transformed into different automake-known suffixes in different Makefiles was confusing Automake. The script probes custom suffix transformations, object renaming, or suffix-driven source discovery in generated make rules. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_PROG_CXX`, `AC_CONFIG_FILES`. On the Automake side it manipulates variables/rules including `SUBDIRS`, `bin_PROGRAMS`, `one_SOURCES`, `two_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_PROG_CXX`, `AC_CONFIG_FILES`.
- Important Automake variables or rule knobs: `SUBDIRS`, `bin_PROGRAMS`, `one_SOURCES`, `two_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_PROG_CXX`, `AC_CONFIG_FILES`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUBDIRS`, `bin_PROGRAMS`, `one_SOURCES`, `two_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- The scenario relies on external tool behavior such as `strip`, compiler suffix handling, or make suffix rules, which may vary by environment.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `$FGREP '.c' Makefile.in sub/Makefile.in # For debugging.`; `grep '^\.cc\.o:' Makefile.in`; `grep '^\.c\.o:' sub/Makefile.in`; `$FGREP '.cc' sub/Makefile.in && exit 1`.
