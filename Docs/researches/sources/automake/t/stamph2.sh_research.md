# Research: sources/automake/t/stamph2.sh

## Purpose
Make sure stamp-h* files are created where we expect The script is a focused shell regression test that stages a minimal Automake project and verifies one specific generation or parser behavior. It stages Autoconf inputs using macros such as `AC_CONFIG_HEADERS`, `AC_OUTPUT`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_CONFIG_HEADERS`, `AC_OUTPUT`.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script.

## Integration Points
- Autoconf integration is driven through `AC_CONFIG_HEADERS`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- The script is intentionally minimal, so it covers one narrow regression surface and may miss adjacent interactions outside this staged project shape.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Representative assertions in this script include `test -f stamp-h1`; `test -f stamp-h2`; `test -f stamp-h3`; `test -f sdir1/stamp-h4`; `test -f sdir1/stamp-h5`.
