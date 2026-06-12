# Research: sources/automake/t/dist-auxfile-2.sh

## Purpose
Files specified by AC_REQUIRE_AUX_FILE must exist, and if a Makefile is present in the build-aux directory, they correctly get automatically distributed. Related to automake bug#9651.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `am_create_testdir`.
- Autoconf/Automake entry points under test include `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_REQUIRE_AUX_FILE`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `sub/Makefile.am`.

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
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `ls -l $(distdir) $(distdir)/* ;: For debugging.`; `test -f $(distdir)/sub/zardoz`; `test -f sub/install-sh`.
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
