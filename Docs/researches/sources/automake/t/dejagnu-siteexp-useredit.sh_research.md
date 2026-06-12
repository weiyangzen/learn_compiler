# Research: sources/automake/t/dejagnu-siteexp-useredit.sh

## Purpose
Check that the user can edit the Makefile-generated site.exp, and have its edits survive to the remaking of that file.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`, `AUTOMAKE_OPTIONS`, `DEJATOOL`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `testsuite/Makefile.am`, `testsuite/foo.test/foo.exp`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `grep`, `mkdir`, `touch`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- DejaGnu support is part of the surface area here, so the script checks files that the test-driver layer later consumes.

## Risks
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- DejaGnu helper generation is easy to regress because ordering, append/extend semantics, and user edits all feed the same output files.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `grep '|objdir|' testsuite/site.exp`; `test $($FGREP -c '|objdir|' testsuite/site.exp) -eq 1`; `grep 'PASS: test_obj' testsuite/foo.sum`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
