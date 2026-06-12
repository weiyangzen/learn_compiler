# Research: sources/automake/t/cond34.sh

## Purpose
Check for _DEPENDENCIES definition with conditional _LDADD. Report from Elena A. Vengerova.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `OBJEXT`, `CC`, `AUTOMAKE_OPTIONS`.
- Autoconf/Automake entry points under test include `AM_CONDITIONAL`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `OBJEXT`, `CC`, `AUTOMAKE_OPTIONS`, `bin_PROGRAMS`, `test1_LDADD`, `test2_LDADD`, `test2_DEPENDENCIES`, `test1_DEPENDENCIES`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, uses harness-managed `run_make` calls.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, the harness `run_make` helper.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Conditional expansion is a risk area because Automake can accidentally leave behind stale rules, omit targets, or mis-handle guarded hooks.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Dependency tracking is fragile when auxiliary directories, post-processing, or compiler-specific dep modes alter where `.Po` files should appear.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `$FGREP 'BEG: one.z somethingelse.a :END' stdout`; `$FGREP 'BEG: three.z :END' stdout`; `$FGREP 'BEG: two.z somethingelse.a :END' stdout`; `$FGREP 'BEG: two.z somethingelse.a :END' stdout`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
