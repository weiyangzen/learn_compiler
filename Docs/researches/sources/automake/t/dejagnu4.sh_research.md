# Research: sources/automake/t/dejagnu4.sh

## Purpose
Check that the DejaGnu rules work for a simple program and test case. Also check PR 488: Failure of the first of several tools tested. From the original bug report: If you use dejagnu for testing and have multiple tools (i.e., multiple entries in the DEJATOOL variable) then the success/failure of "make check" is only dependent on the success/failure of the tests on the final tool. Thus there may be failures in the tests on previous tools, but at first glance "make check" has passed.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`.
- Autoconf/Automake entry points under test include `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_RUNTESTFLAGS`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`, `EXTRA_DIST`, `AUTOMAKE_OPTIONS`, `DEJATOOL`, `AM_RUNTESTFLAGS`.
- Temporary fixtures and outputs include `hammer`, `spanner`, `configure.ac`, `Makefile.am`, `testsuite/Makefile.am`, `testsuite/hammer.test/hammer.exp`, `testsuite/spanner.test/spanner.exp`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `runtest`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `sed`, `chmod`, `mkdir`, `rm`, `mv`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- DejaGnu support is part of the surface area here, so the script checks files that the test-driver layer later consumes.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Dependency tracking is fragile when auxiliary directories, post-processing, or compiler-specific dep modes alter where `.Po` files should appear.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f testsuite/hammer.log`; `test -f testsuite/hammer.sum`; `test -f testsuite/spanner.log`; `test -f testsuite/spanner.sum`; `$MAKE check && exit 1`, ....
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
