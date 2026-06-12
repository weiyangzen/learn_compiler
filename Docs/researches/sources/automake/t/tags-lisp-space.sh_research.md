# Research: sources/automake/t/tags-lisp-space.sh

## Purpose
Test to ensure the space after $(LISP) for make tags is present if there are CONFIG_HEADERS. See automake bug#38139. The script exercises tag-related rules such as `tags`, `ctags`, `etags`, or path handling for generated tag targets. It stages Autoconf inputs using macros such as `AC_CONFIG_FILES`, `AC_CONFIG_HEADERS`, `AM_PATH_LISPDIR`, `AC_OUTPUT`.

## Important APIs/Data Structures
- Autoconf/Automake macros in the fixture: `AC_CONFIG_FILES`, `AC_CONFIG_HEADERS`, `AM_PATH_LISPDIR`, `AC_OUTPUT`.
- `run_make` executes the generated testsuite while capturing normalized stdout/stderr for later assertions.

## Control Flow
- The script boots the standard shell harness with `test-init.sh`, which supplies tool variables, temp workspace setup, and common failure helpers.
- Project metadata is synthesized in-place through heredocs for `Makefile.am`, `configure.ac`, and sometimes auxiliary source files or subdirectory inputs.
- After generating templates, the script runs `configure` to materialize output files and to verify that generated rules survive an actual configuration pass.
- A final execution phase invokes `make` or `run_make` and inspects resulting logs, summaries, built files, or cleanup effects.
- The script ends with direct `grep`, `diff`, or `test` assertions that encode the expected regression signature.

## Dependencies
- `test-init.sh` provides the common Automake test harness environment.
- Core external tools exercised here are `aclocal`, `autoconf`, `automake`, the generated `configure` script.

## Integration Points
- Autoconf integration is driven through `AC_CONFIG_FILES`, `AC_CONFIG_HEADERS`, `AM_PATH_LISPDIR`, `AC_OUTPUT`, which determines which generated rules and substitutions Automake emits.
- `config.status` output generation is part of the coverage, tying Automake file lists to Autoconf substitution and header regeneration behavior.

## Risks
- Behavior is delegated to the host `make` and shell, so portability issues can come from toolchain differences rather than Automake logic alone.

## Test/Build Signals
- The script executes `configure`, so it validates generated Autoconf/Automake integration rather than only static `Makefile.in` text.
- Build or test execution is exercised through `make`/`run_make`, not just file generation.
- Generated files and logs are verified with line-oriented pattern matching, making the test sensitive to wording and rule layout changes.
- Representative assertions in this script include `run_make -O -E tags`; `grep 'No rule to make target' stderr && exit 1`.
