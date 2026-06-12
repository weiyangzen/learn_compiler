# Research: sources/automake/t/distcheck-override-dvi.sh

## Purpose
TeX and texi2dvi should not be needed or invoked.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `TEX`, `required`.
- Autoconf/Automake entry points under test include `AC_OUTPUT`, `AM_DISTCHECK_DVI_TARGET`.
- Generated `Makefile.am` data is organized around variables such as `AM_DISTCHECK_DVI_TARGET`, `info_TEXINFOS`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `'makeinfo'`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `sed`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
