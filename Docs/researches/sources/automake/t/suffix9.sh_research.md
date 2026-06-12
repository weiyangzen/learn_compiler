# Research: sources/automake/t/suffix9.sh

## Purpose
Make sure that Automake choose the shorter route between suffixes (related to PR/37) The script probes custom suffix transformations, object renaming, or suffix-driven source discovery in generated make rules. It stages Autoconf inputs using macros such as `AC_PROG_CC`. On the Automake side it manipulates variables/rules including `bin_PROGRAMS`, `foo_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`.
- Important Automake variables or rule knobs: `bin_PROGRAMS`, `foo_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `bin_PROGRAMS`, `foo_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- The scenario relies on external tool behavior such as `strip`, compiler suffix handling, or make suffix rules, which may vary by environment.

## Test/Build Signals
- Success is signaled by the scripted command sequence completing without tripping the harness failure helpers.
