# Research: sources/automake/t/dist-repeated.sh

## Purpose
Test that we can distribute the same file as many times as we want. The distdir target should take care of not copying it more than one time anyway.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `ocwd`, `PATH`.
- Generated `Makefile.am` data is organized around variables such as `bin_PROGRAMS`, `foo_SOURCES`, `bar_SOURCES`, `python_PYTHON`, `EXTRA_DIST`, `AUTOMAKE_OPTIONS`, `CC`, `pythondir`, `PYTHON`.
- Temporary fixtures and outputs include `Makefile.am`, `bin/cp`, `foo.c`, `bar.py`, `py-compile`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- Control flow includes shell loops to iterate over repeated checks and conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `grep`, `chmod`, `mkdir`, `cp`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Dependency tracking is fragile when auxiliary directories, post-processing, or compiler-specific dep modes alter where `.Po` files should appear.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test `grep ' foo\.c '  dist.txt | wc -l` -eq 3`; `test `grep ' bar\.py ' dist.txt | wc -l` -eq 2`; `test -f cp-wrapper-has-seen-foo-c && test -f cp-wrapper-has-seen-bar-py \`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
