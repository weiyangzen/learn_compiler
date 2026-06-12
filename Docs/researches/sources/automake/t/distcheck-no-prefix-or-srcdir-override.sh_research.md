# Research: sources/automake/t/distcheck-no-prefix-or-srcdir-override.sh

## Purpose
Check that "make distcheck" overrides any --srcdir or --prefix flag (mistakenly) defined in $(AM_DISTCHECK_CONFIGURE_FLAGS) or $(DISTCHECK_CONFIGURE_FLAGS).  See automake bug#14991.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `orig_cwd`, `DISTCHECK_CONFIGURE_FLAGS`.
- Autoconf/Automake entry points under test include `AM_DISTCHECK_CONFIGURE_FLAGS`.
- Generated `Makefile.am` data is organized around variables such as `AM_DISTCHECK_CONFIGURE_FLAGS`.
- Temporary fixtures and outputs include `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, uses harness-managed `run_make` calls.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, the harness `run_make` helper.
- Supporting shell utilities include `grep`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep "expected an absolute directory name for --prefix" stderr || exit 99`; `grep "cannot find sources.* in foobar" stderr || exit 99`; `test ! -s stderr`; `grep '/configure .* --srcdir am-src'   t || exit 99`; `grep '/configure .* --prefix am-pfx'   t || exit 99`, ....
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
