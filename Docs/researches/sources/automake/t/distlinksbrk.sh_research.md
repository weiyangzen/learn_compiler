# Research: sources/automake/t/distlinksbrk.sh

## Purpose
Check that distributed broken symlinks cause 'make dist' to fail, and to do so with (mostly) meaningful diagnostic.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `lnk_base`, `lnk1`, `lnk2`, `lnka`, `lnkb`.
- Autoconf/Automake entry points under test include `AC_OUTPUT`.
- Temporary fixtures and outputs include `configure.ac`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, uses harness-managed `run_make` calls.
- Control flow includes shell loops to iterate over repeated checks.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, the harness `run_make` helper.
- Supporting shell utilities include `ln`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Filesystem-dependent symlink behavior can change across hosts, which affects copied distribution contents and cleanup expectations.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test ! -e $lnk1`; `test ! -e $lnk2`; `test ! -e $lnka`; `test ! -e $lnkb`; `test -h $lnk1`, ....
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
