# Research: sources/automake/t/depdist.sh

## Purpose
Make sure depcomp is found for the distribution. From Eric Magnien.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`.
- Autoconf/Automake entry points under test include `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`, `bin_PROGRAMS`, `foo_SOURCES`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `subdir/foo.c`, `subdir/Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- Control flow includes shell loops to iterate over repeated checks and conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `cc`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `grep`, `mkdir`, `rm`, `mv`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `ls -l $(distdir)/*`; `test -f $(distdir)/config/depcomp`.
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
