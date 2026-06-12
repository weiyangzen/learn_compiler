# Research: sources/automake/t/dejagnu-relative-srcdir.sh

## Purpose
Check that DejaGnu testsuites have 'srcdir' defined to a relative path (both as TCL variable and as environment variable).

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`.
- Autoconf/Automake entry points under test include `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`, `AUTOMAKE_OPTIONS`, `DEJATOOL`, `EXTRA_DIST`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `testsuite/Makefile.am`, `testsuite/lib/tcl.exp`, `testsuite/env.test/env.exp`, `testsuite/tcl.test/tcl.exp`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `runtest`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- DejaGnu support is part of the surface area here, so the script checks files that the test-driver layer later consumes.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- DejaGnu helper generation is easy to regress because ordering, append/extend semantics, and user edits all feed the same output files.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f testsuite/env.log`; `test -f testsuite/env.sum`; `test -f testsuite/tcl.log`; `test -f testsuite/tcl.sum`.
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
