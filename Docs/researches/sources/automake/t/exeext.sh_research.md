# Research: sources/automake/t/exeext.sh

## Purpose
Test to make sure '.' in an exe name doesn't fool us. Report from Robert Collins. Also make sure we rewrite conditionals variables. Also check for PR/352. Also make sure the old definitions of bin_PROGRAMS and friend aren't left around.  Report from Jim Meyering.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`.
- Autoconf/Automake entry points under test include `AC_PROG_CC`, `AM_CONDITIONAL`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `bin_PROGRAMS`, `sbin_PROGRAMS`, `check_PROGRAMS`, `libexec_PROGRAMS`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, uses harness-managed `run_make` calls.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `cc`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, the harness `run_make` helper.
- Supporting shell utilities include `grep`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Conditional expansion is a risk area because Automake can accidentally leave behind stale rules, omit targets, or mis-handle guarded hooks.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep '^maude$(EXEEXT):' Makefile.in`; `grep '^maude\.static$(EXEEXT):' Makefile.in`; `grep '^maude3$(EXEEXT):' Makefile.in`; `grep '^mt$(EXEEXT):' Makefile.in`; `grep '^rmt$(EXEEXT):' Makefile.in`, ....
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
