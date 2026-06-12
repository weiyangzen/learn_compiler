# Research: sources/automake/t/distcheck-missing-m4.sh

## Purpose
Test that we can define a distcheck-hook to diagnose m4 files missing from the dist tarball (interaction with '--install'). See automake bug#9037.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `cwd`, `ACLOCAL`, `ACLOCAL_PATH`.
- Autoconf/Automake entry points under test include `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `ACLOCAL_AMFLAGS`.
- Temporary fixtures and outputs include `Makefile.am`, `configure.ac`, `acdir/dirlist`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets, uses harness-managed `run_make` calls.
- Control flow includes shell loops to iterate over repeated checks.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`, the harness `run_make` helper.
- Supporting shell utilities include `grep`, `mkdir`, `rm`, `cp`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Distribution regressions can hide until tarball validation runs, so packaging order, readonly trees, and rebuild semantics are key failure modes.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `$EGREP 'MY_(FOO|BAR|BAZ|ZAR)' configure && exit 1 # Sanity check.`; `$EGREP -i 'mkdir:|:.*(permission|denied)' output && exit 1`; `grep -v 'rm -rf ' output | grep -i 'autom4te.*\.cache' && exit 1`; `test -f m4/bar.m4 # Sanity check.`; `test -f m4/baz.m4 # Likewise.`, ....
- `make distcheck` is the strongest end-to-end signal because it validates archive creation, unpacking, rebuilds, tests, and cleanup in one path.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
