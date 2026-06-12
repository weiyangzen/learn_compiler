# Research: sources/automake/t/distlinks.sh

## Purpose
Check that distributed symlinks in the source tree will be expanded as regular files in $(distdir).

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `e`, `file`.
- Autoconf/Automake entry points under test include `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `EXTRA_DIST`, `e`, `file`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- Control flow includes shell loops to iterate over repeated checks.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `filesystem symlink support`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `diff`, `ln`, `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Filesystem-dependent symlink behavior can change across hosts, which affects copied distribution contents and cleanup expectations.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `ls -l $(distdir) $(distdir)/B`; `test -f $$link || fail "$$link is not a regular file"; \`; `test ! -h $$link || fail "$$link is a symlink"; \`; `diff $$file $$link || fail "$$link differs from $$file"; \`; `ls -l . A B`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
