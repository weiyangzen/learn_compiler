# Research: sources/automake/t/dejagnu7.sh

## Purpose
Check that "make check" fails, when we invoke DejaGnu tests with --status (to detect TCL errors) on a file with TCL errors.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`.
- Autoconf/Automake entry points under test include `AC_CONFIG_FILES`, `AC_OUTPUT`, `AM_RUNTESTFLAGS`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`, `AUTOMAKE_OPTIONS`, `DEJATOOL`, `AM_RUNTESTFLAGS`.
- Temporary fixtures and outputs include `failtcl`, `configure.ac`, `Makefile.am`, `testsuite/Makefile.am`, `testsuite/failtcl.test/failtcl.exp`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `runtest`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `grep`, `chmod`, `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- DejaGnu support is part of the surface area here, so the script checks files that the test-driver layer later consumes.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- DejaGnu helper generation is easy to regress because ordering, append/extend semantics, and user edits all feed the same output files.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `$MAKE check && exit 1`; `test -f testsuite/failtcl.log`; `test -f testsuite/failtcl.sum`; `$FGREP 'missing close-brace' testsuite/failtcl.sum`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
