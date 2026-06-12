# Research: sources/automake/t/cond39.sh

## Purpose
Build either as CONFIG_FILE or as PROGRAM.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`, `bindir`.
- Autoconf/Automake entry points under test include `AC_PROG_CC`, `AM_CONDITIONAL`, `AM_COND_IF`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `SUBDIRS`, `bin_PROGRAMS`, `prog1_SOURCES`, `bin_SCRIPTS`, `CLEANFILES`, `prog2_SOURCES`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `sub/Makefile.am`, `prog.c`, `prog1.in`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE`, `run_make` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets, uses harness-managed `run_make` calls.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `cc`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`, the harness `run_make` helper.
- Supporting shell utilities include `grep`, `chmod`, `mkdir`, `cp`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Conditional expansion is a risk area because Automake can accidentally leave behind stale rules, omit targets, or mis-handle guarded hooks.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.
- Cleanup targets must remove only generated artifacts; deleting source-side files or preserving stale build outputs would both be regressions.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f prog1 || test -f prog1$(EXEEXT)`; `test -f sub/prog2 || test -f sub/prog2$(EXEEXT)`; `test ! -f prog1 && test ! -f prog1$(EXEEXT)`; `test ! -f sub/prog2 && test ! -f sub/prog2$(EXEEXT)`; `grep 'overriding commands' stderr && exit 1`, ....
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
