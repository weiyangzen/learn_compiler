# Research: sources/automake/t/depcomp8a.sh

## Purpose
Test for regressions in computation of names of .Po files for automatic dependency tracking. Keep this in sync with sister test 'depcomp8b.sh', which checks the same thing for libtool objects.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`, `DISTCHECK_CONFIGURE_FLAGS`.
- Autoconf/Automake entry points under test include `AC_PROG_CC`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `bin_PROGRAMS`, `zardoz_SOURCES`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `foo.c`, `sub/bar.c`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `cc`, `native execution when runtime output is compared`, `native execution when runtime output is compared`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `grep`, `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Dependency tracking is fragile when auxiliary directories, post-processing, or compiler-specific dep modes alter where `.Po` files should appear.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep '\.P' Makefile.in # For debugging.`; `grep '\./\$(DEPDIR)/foo\.Po' Makefile.in`; `grep '\./\$(DEPDIR)/bar\.Po' Makefile.in`; `grep '/\./\$(DEPDIR)' Makefile.in && exit 1`; `grep '\.P' Makefile.in # For debugging.`, ....
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
