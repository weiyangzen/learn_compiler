# Research: sources/automake/t/spell.sh

## Purpose
Test to make sure misspellings in _SOURCES variables cause failure. The script deliberately misspells Automake variables or prefixes to verify diagnostics and typo recovery. On the Automake side it manipulates variables/rules including `bin_PROGRAMS`, `zardoz_SOURCES`, `boo_SOURCES`.

## Important APIs/Data Structures
- Important Automake variables or rule knobs: `bin_PROGRAMS`, `zardoz_SOURCES`, `boo_SOURCES`.
- `AUTOMAKE_fails`/`AUTOCONF_fails` are used as negative-path APIs: failure itself is expected output, not an exceptional condition.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The central branch expects a generator failure first, captures `stderr`, and verifies that the diagnostic points at the intended malformed construct.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`.

## Integration Points
- Automake integration points include `bin_PROGRAMS`, `zardoz_SOURCES`, `boo_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Diagnostics are matched by exact or near-exact text, so benign wording changes can break the test without a semantic regression.

## Test/Build Signals
- Negative-path coverage is present via expected tool failure and stderr inspection.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `AUTOMAKE_fails`; `grep 'Makefile.am:3:.*boo' stderr`.
