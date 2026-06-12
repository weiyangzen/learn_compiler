# Research: sources/automake/t/cond33.sh

## Purpose
Check that conditionally-defined install directories are handled correctly. Report from Ralf Corsepius.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `cwd`.
- Autoconf/Automake entry points under test include `AM_CONDITIONAL`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `include_foodir`, `include_foo_HEADERS`, `bardir`, `dist_bar_SCRIPTS`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `chmod`, `mkdir`, `rm`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Conditional expansion is a risk area because Automake can accidentally leave behind stale rules, omit targets, or mis-handle guarded hooks.
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f $(distdir)/foo.h`; `test -f $(distdir)/x.sh`; `test ! -e bin`; `test -d inc/foo`; `test ! -e inc/foo/foo.h`, ....
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
