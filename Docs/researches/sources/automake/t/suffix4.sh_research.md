# Research: sources/automake/t/suffix4.sh

## Purpose
Test to make sure Automake doesn't abort on user-defined extensions. Based on a report from Dmitry Mikhin <dmitrym@acres.com.au>. The script probes custom suffix transformations, object renaming, or suffix-driven source discovery in generated make rules. On the Automake side it manipulates variables/rules including `SUFFIXES`, `bin_PROGRAMS`, `foo_SOURCES`.

## Important APIs/Data Structures
- Important Automake variables or rule knobs: `SUFFIXES`, `bin_PROGRAMS`, `foo_SOURCES`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `automake`.

## Integration Points
- Automake integration points include `SUFFIXES`, `bin_PROGRAMS`, `foo_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.
- The primary contract boundary is `Makefile.in`; the script treats specific rule fragments there as the observable API of Automake generation.

## Risks
- The test depends on generated `Makefile.in` shape, which can be brittle across rule refactors that preserve behavior but change formatting.
- The scenario relies on external tool behavior such as `strip`, compiler suffix handling, or make suffix rules, which may vary by environment.

## Test/Build Signals
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `grep '^\.SUFFIXES:' Makefile.in | sed -e 's/$/ /' > suffixes`; `$FGREP ' .k ' suffixes`.
