# Research: sources/automake/t/subobj.sh

## Purpose
Test of subdir objects with C and C++. The script targets `subdir-objects` behavior, renamed object paths, cleanup rules, or VPATH interactions for sources below subdirectories. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_YACC`, `AC_CONFIG_FILES`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `SUBDIRS`, `bin_PROGRAMS`, `wish_SOURCES`, `dream_SOURCES`, `AUTOMAKE_OPTIONS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_YACC`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_INIT_AUTOMAKE`.
- Important Automake variables or rule knobs: `SUBDIRS`, `bin_PROGRAMS`, `wish_SOURCES`, `dream_SOURCES`, `AUTOMAKE_OPTIONS`.
- `AUTOMAKE_fails`/`AUTOCONF_fails` are used as negative-path APIs: failure itself is expected output, not an exceptional condition.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The central branch expects a generator failure first, captures `stderr`, and verifies that the diagnostic points at the intended malformed construct.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_PROG_CXX`, `AC_PROG_YACC`, `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_INIT_AUTOMAKE`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUBDIRS`, `bin_PROGRAMS`, `wish_SOURCES`, `dream_SOURCES`, `AUTOMAKE_OPTIONS`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- Diagnostics are matched by exact or near-exact text, so benign wording changes can break the test without a semantic regression.
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- Path-sensitive assertions make the coverage vulnerable to platform path conventions, VPATH differences, and timestamp ordering issues.

## Test/Build Signals
- Negative-path coverage is present via expected tool failure and stderr inspection.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `AUTOMAKE_fails`; `grep "^Makefile\.am:3:.*'generic/a\.c'.* in a subdirectory" stderr`; `grep "^Makefile\.am:[34]:.*'another/z\.cxx'.* in a subdirectory" stderr`; `grep "^sub/Makefile\.am:1:.*'generic/b\.c'.* in a subdirectory" stderr`; `grep "option 'subdir-objects' is disabled" stderr`.
