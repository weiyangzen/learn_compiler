# Research: sources/automake/t/strictness-precedence.sh

## Purpose
strictness-precedence.sh is a focused Automake regression test. The script checks warning category precedence and Automake strictness selection rules. It stages Autoconf inputs using macros such as `AM_INIT_AUTOMAKE`. On the Automake side it manipulates variables/rules including `AUTOMAKE_OPTIONS`.

## Important APIs/Data Structures
- Local shell helpers: `set_strictness()`, `ok()`, `ko()`.
- Autoconf/Automake macros in the fixture: `AM_INIT_AUTOMAKE`.
- Important Automake variables or rule knobs: `AUTOMAKE_OPTIONS`.
- `AUTOMAKE_fails`/`AUTOCONF_fails` are used as negative-path APIs: failure itself is expected output, not an exceptional condition.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- Local helper functions (`set_strictness`, `ok`, `ko`) encapsulate repeated assertions or fixture generation before the main scenario executes.
- The central branch expects a generator failure first, captures `stderr`, and verifies that the diagnostic points at the intended malformed construct.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `automake`, `aclocal`.

## Integration Points
- Autoconf integration is driven through `AM_INIT_AUTOMAKE`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `AUTOMAKE_OPTIONS`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Diagnostics are matched by exact or near-exact text, so benign wording changes can break the test without a semantic regression.

## Test/Build Signals
- Negative-path coverage is present via expected tool failure and stderr inspection.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `AUTOMAKE_fails $*`; `grep 'required file.*README' stderr`.
