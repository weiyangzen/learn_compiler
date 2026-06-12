# Research: sources/automake/t/subobj8.sh

## Purpose
Make sure 'compile' is included when subdir-objects is used in a subdir. The script targets `subdir-objects` behavior, renamed object paths, cleanup rules, or VPATH interactions for sources below subdirectories. It stages Autoconf inputs using macros such as `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `AC_CONFIG_FILES`. On the Automake side it manipulates variables/rules including `SUBDIRS`, `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `mumble_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `SUBDIRS`, `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `mumble_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `AC_CONFIG_FILES`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUBDIRS`, `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `mumble_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- Representative assertions in this script include `test -f tools/compile`.
