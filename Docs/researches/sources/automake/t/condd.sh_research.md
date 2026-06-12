# Research: sources/automake/t/condd.sh

## Purpose
Test for bug in conditionals.

## Important APIs/Data Structures
- Autoconf/Automake entry points under test include `AC_DEFUN`, `AM_CONDITIONAL`, `AC_CONFIG_FILES`, `AC_OUTPUT`.
- Generated `Makefile.am` data is organized around variables such as `AUTOMAKE_OPTIONS`, `CC`, `SUBDIRS`, `bin_PROGRAMS`, `hello_SOURCES`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `foo/Makefile.am`, `bar/Makefile.am`, `hello-common.c`, `hello-cond1.c`, `hello-generic.c`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `grep`, `mkdir`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.
- It also exercises distribution and cleanup integration, validating the targets Automake emits for packaging, unpacking, and tree sanitization.

## Risks
- Conditional expansion is a risk area because Automake can accidentally leave behind stale rules, omit targets, or mis-handle guarded hooks.
- Directory staging is sensitive to duplicate entries, path normalization, and accidental writes into the source tree.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f $(distdir)/foo/Makefile.am`; `test -f $(distdir)/bar/Makefile.am`; `test -f $(distdir)/hello-common.c`; `test -f $(distdir)/hello-cond1.c`; `test -f $(distdir)/hello-generic.c`, ....
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
