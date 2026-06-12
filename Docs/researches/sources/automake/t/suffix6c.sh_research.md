# Research: sources/automake/t/suffix6c.sh

## Purpose
Test to make sure that '.o' and '.obj' are handled like '.$(OBJEXT)'. See also related "grepping" test 'suffix6.sh'. The script probes custom suffix transformations, object renaming, or suffix-driven source discovery in generated make rules. It stages Autoconf inputs using macros such as `AC_SUBST`, `AC_OUTPUT`. On the Automake side it manipulates variables/rules including `SUFFIXES`, `bin_PROGRAMS`, `foo_SOURCES`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_SUBST`, `AC_OUTPUT`.
- Important Automake variables or rule knobs: `SUFFIXES`, `bin_PROGRAMS`, `foo_SOURCES`.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.

## Integration Points
- Autoconf integration is driven through `AC_SUBST`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- Automake integration points include `SUFFIXES`, `bin_PROGRAMS`, `foo_SOURCES`, all of which steer rule expansion in the staged `Makefile.am`.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.
- The scenario relies on external tool behavior such as `strip`, compiler suffix handling, or make suffix rules, which may vary by environment.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `diff foo.XxX foo.exp`; `run_make OBJEXT=o`; `diff foo.XxX foo.exp`; `run_make OBJEXT=obj`; `diff foo.XxX foo.exp`.
