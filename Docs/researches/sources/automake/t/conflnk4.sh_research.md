# Research: sources/automake/t/conflnk4.sh

## Purpose
Test to make sure links to _identical files_ created by AC_CONFIG_LINKS get removed with 'make distclean' only if doing a VPATH build.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_CONFIG_FILES`, `AC_CONFIG_LINKS`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`.
- Temporary fixtures and outputs include `Makefile.am`, `configure.ac`, `src`, `sdir/Makefile.am`, `sdir/src2`, `nonmk-subdir/src3`, `sdir/mk-subdir/src4`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Cleanup targets must remove only generated artifacts; deleting source-side files or preserving stale build outputs would both be regressions.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f $(distdir)/src`; `test -f $(distdir)/sdir/src2`; `test -f $(distdir)/nonmk-subdir/src3`; `test -f $(distdir)/sdir/mk-subdir/src4`; `test -f ../src`, ....
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
