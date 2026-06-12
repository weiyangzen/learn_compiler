# Research: sources/automake/t/confh-subdir-clean.sh

## Purpose
Test to make sure config headers in subdirectories are cleaned.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_CONFIG_HEADERS`, `AC_OUTPUT`.
- Temporary fixtures and outputs include `configure.ac`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `mkdir`, `touch`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- Generated configuration headers feed into later compilation or installation steps, making configure-time output part of the integration contract.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Cleanup targets must remove only generated artifacts; deleting source-side files or preserving stale build outputs would both be regressions.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f sub/stamp-h1`; `test -f sub/stamp-h1`; `test -f sub/stamp-h1 && exit 1`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
