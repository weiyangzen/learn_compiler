# Research: sources/automake/t/subdir.sh

## Purpose
Test to make sure install-sh and mkinstalldirs correctly found in subdirs. The script focuses on `SUBDIRS`, recursive configure/make generation, ordering, conditional recursion, or cleaning behavior across nested directories. It stages Autoconf inputs using macros such as `AC_CONFIG_FILES`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `SUBDIRS`, `pkgdata_DATA`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `SUBDIRS`, `pkgdata_DATA`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.

## Integration Points
- Autoconf integration is driven through `AC_CONFIG_FILES`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUBDIRS`, `pkgdata_DATA`, all of which steer rule expansion in the staged `Makefile.am`.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- Success is signaled by the scripted command sequence completing without tripping the harness failure helpers.
