# Research: sources/automake/t/tags2.sh

## Purpose
tags2.sh is a focused Automake regression test. The script exercises tag-related rules such as `tags`, `ctags`, `etags`, or path handling for generated tag targets. It stages Autoconf inputs using macros such as `AC_PROG_CC`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `bin_PROGRAMS`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_PROG_CC`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `bin_PROGRAMS`.
- `AUTOMAKE_fails`/`AUTOCONF_fails` are used as negative-path APIs: failure itself is expected output, not an exceptional condition.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The central branch expects a generator failure first, captures `stderr`, and verifies that the diagnostic points at the intended malformed construct.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`.
- Compiler or language probes are part of the fixture, so the scenario depends on the corresponding Autoconf language support being available.

## Integration Points
- Autoconf integration is driven through `AC_PROG_CC`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `bin_PROGRAMS`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Diagnostics are matched by exact or near-exact text, so benign wording changes can break the test without a semantic regression.

## Test/Build Signals
- Negative-path coverage is present via expected tool failure and stderr inspection.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `AUTOMAKE_fails`; `grep 'define.*TAGS_DEPENDENCIES.*without' stderr`; `grep 'define.*TAGS_DEPENDENCIES.*without' stderr && exit 1`.
