# Research: sources/automake/t/distcheck-hook2.sh

## Purpose
Check that no 'distcheck-hook' target is created automatically by Automake, and that a used-defined 'distcheck-hook' is *not* honored in a subpackage Makefile.am.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_CONFIG_SUBDIRS`, `AC_OUTPUT`, `AC_INIT`, `AM_INIT_AUTOMAKE`, `AC_CONFIG_FILES`.
- Temporary fixtures and outputs include `configure.ac`, `subpkg/configure.ac`, `Makefile.am`, `subpkg/Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `grep`, `chmod`, `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `ls -l $(distdir)`; `ls -l $(srcdir)`; `test -f $(srcdir)/dc-hook-has-run`; `ls -l $(srcdir)`; `test ! -r $(srcdir)/dc-hook-has-run`, ....
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
