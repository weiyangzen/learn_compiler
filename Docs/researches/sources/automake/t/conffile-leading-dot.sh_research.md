# Research: sources/automake/t/conffile-leading-dot.sh

## Purpose
Automake must complain if AC_CONFIG_FILES is passed something starting with a dot (like "./Makefile"), since the remake rules might be subtly broken in that case.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`.
- Autoconf/Automake entry points under test include `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Temporary fixtures and outputs include `configure.ac`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets, uses harness-managed `run_make` calls.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `GNUmake`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`, the harness `run_make` helper.
- Supporting shell utilities include `grep`, `sed`, `touch`, `rm`, `mv`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep "^configure\.ac:3:.*'\\./Makefile'" stderr`; `grep "^configure\.ac:3:.* omit leading '\\./'" stderr`; `grep "^configure\.ac:3:.*remake rules might be subtly broken" stderr`; `grep "^configure\.ac:4:.*'\\./foo'" stderr`; `grep "^configure\.ac:4:.* omit leading '\\./'" stderr`, ....
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
