# Research: sources/automake/t/dist-auxdir-many-subdirs.sh

## Purpose
It should be legitimate for many subdir Makefiles to require the same config-aux files.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `am_create_testdir`, `required`, `count`, `ocwd`, `auxdir`, `distdir`.
- Autoconf/Automake entry points under test include `AC_INIT`, `AC_CONFIG_AUX_DIR`, `AM_INIT_AUTOMAKE`, `AC_PROG_CC`, `AM_PATH_PYTHON`, `AM_PATH_LISPDIR`, `AC_CONFIG_FILES`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.stub`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it invokes one or more `make` targets.
- Control flow includes shell loops to iterate over repeated checks and conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `cc`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, `make`.
- Supporting shell utilities include `chmod`, `mkdir`, `touch`, `cp`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.
- The script explicitly probes source-tree versus build-tree behavior, which is where linked files and cleanup rules often diverge.

## Risks
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f $auxdir/$f`; `test -f $distdir/$auxdir/$f`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
