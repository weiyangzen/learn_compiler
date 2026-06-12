# Research: sources/automake/t/confh5.sh

## Purpose
Make sure we do not distribute header sources when they are built.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_SUBST`, `AC_CONFIG_FILES`, `AC_CONFIG_HEADERS`, `AC_OUTPUT`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `include/config.h.in.in`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOHEADER`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoheader`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `grep`, `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- Generated configuration headers feed into later compilation or installation steps, making configure-time output part of the integration contract.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f $(distdir)/config.h.in`; `test -f $(distdir)/include/config.h.in.in`; `test ! -f $(distdir)/include/config.h.in`; `test ! -r $(distdir)/include/config.h.in`; `grep '/\*.*#undef.*NameToBeGrepped' include/config.h`.
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
