# Research: sources/automake/t/deleted-m4.sh

## Purpose
The stub rules emitted to work around the "deleted header problem" for '.m4' files shouldn't prevent the remake rules from correctly erroring out when a still-required file is missing. See also discussion about automake bug#9768.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_OUTPUT`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `zardoz.m4`, `foobar.m4`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets, uses harness-managed `run_make` calls.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`, the harness `run_make` helper.
- Supporting shell utilities include `grep`, `rm`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep ' foobar\.m4:1:.*zardoz\.m4.*does not exist' output`; `$FGREP -v ' foobar.m4:1:' output | $FGREP 'foobar.m4' && exit 1`; `grep 'foobar\.m4.*does not exist' output`; `$FGREP 'zardoz.m4' output && exit 1`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
