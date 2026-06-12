# Research: sources/automake/t/dist-missing-included-m4.sh

## Purpose
The stub rules emitted to work around the "deleted header problem" for '.m4' files shouldn't prevent "make" from diagnosing a missing required '.m4' file from a distribution tarball. See discussion about automake bug#9768. See also sister test 'dist-missing-m4.sh'.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `ocwd`.
- Autoconf/Automake entry points under test include `AC_OUTPUT`.
- Temporary fixtures and outputs include `configure.ac`, `foobar.m4`, `zardoz.m4`, `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets, uses harness-managed `run_make` calls.
- Control flow includes shell loops to iterate over repeated checks and conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`, the harness `run_make` helper.
- Supporting shell utilities include `grep`, `mkdir`, `rm`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f $distdir/zardoz.m4 # Sanity check.`; `grep 'zardoz\.m4.*does not exist' output`; `grep 'foobar\.m4' output && exit 1 # No spurious error, please.`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
