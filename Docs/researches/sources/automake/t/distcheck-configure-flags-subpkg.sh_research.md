# Research: sources/automake/t/distcheck-configure-flags-subpkg.sh

## Purpose
Check AM_DISTCHECK_CONFIGURE_FLAGS and DISTCHECK_CONFIGURE_FLAGS are not honored in a subpackage Makefile.am, but the flags from AM_DISTCHECK_CONFIGURE_FLAGS and DISTCHECK_CONFIGURE_FLAGS are passed down to the configure script of the subpackage.  This is explicitly documented in the manual.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `dc`.
- Autoconf/Automake entry points under test include `AC_CONFIG_SUBDIRS`, `AC_MSG_ERROR`, `AC_OUTPUT`, `AM_DISTCHECK_CONFIGURE_FLAGS`.
- Generated `Makefile.am` data is organized around variables such as `AM_DISTCHECK_CONFIGURE_FLAGS`, `DISTCHECK_CONFIGURE_FLAGS`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `subpkg/Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets, uses harness-managed `run_make` calls.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`, the harness `run_make` helper.
- Supporting shell utilities include `grep`, `sed`, `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `$FGREP 'DISTCHECK_CONFIGURE_FLAGS' Makefile.in subpkg/Makefile.in`; `grep '^AM_DISTCHECK_CONFIGURE_FLAGS =' Makefile.in`; `grep '^DISTCHECK_CONFIGURE_FLAGS =' Makefile.in`; `$EGREP '^(AM_)?DISTCHECK_CONFIGURE_FLAGS' subpkg/Makefile.in && exit 1`; `grep '^configure:.* dc=KO am_dc=KO' output`.
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
