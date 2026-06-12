# Research: sources/automake/t/cond35.sh

## Purpose
Check rules output for parser defined conditionally. Report from Roman Fietze.

## Important APIs/Data Structures
- Harness state is carried through shell variables such as `required`.
- Autoconf/Automake entry points under test include `AM_CONDITIONAL`, `AC_PROG_CC`, `AM_PROG_LEX`, `AC_PROG_YACC`, `AC_OUTPUT`, `AM_YFLAGS`, `AM_LFLAGS`.
- Generated `Makefile.am` data is organized around variables such as `AM_YFLAGS`, `AM_LFLAGS`, `BUILT_SOURCES`, `bin_PROGRAMS`, `ta_SOURCES`, `ta_LDADD`, `tb_SOURCES`, `tb_LDADD`.
- Temporary fixtures and outputs include `configure.ac`, `Makefile.am`, `tscan.l`, `tparse.y`, `ta.c`.

## Control Flow
- The script first writes a minimal package layout and scenario-specific fixtures into the temporary test tree.
- It bootstraps the package with `$ACLOCAL`, `$AUTOCONF`, `$AUTOMAKE`, `./configure`, `$MAKE` in the sequence required by the scenario.
- The generated build system is then exercised: it runs `./configure`, invokes one or more `make` targets.
- Control flow includes conditional branches for feature- or platform-sensitive expectations.
- The script finishes with explicit assertions on generated text, filesystem state, or build results so regressions fail fast.

## Dependencies
- The script depends on the shared `test-init.sh` harness for sandbox setup, tool variables, helper functions, and common assertions.
- Declared prerequisites include `'cc lex yacc'`.
- Primary external tools are `aclocal`, `autoconf`, `automake`, the generated `configure` script, `make`.
- Supporting shell utilities include `cp`.

## Integration Points
- The scenario is encoded directly in generated `configure.ac` and `Makefile.am` files, so the test sits on the Autoconf-to-Automake integration boundary.

## Risks
- Conditional expansion is a risk area because Automake can accidentally leave behind stale rules, omit targets, or mis-handle guarded hooks.
- Generated configuration artifacts can go stale if dependency edges between `configure.ac`, `aclocal.m4`, headers, and outputs are wrong.

## Test/Build Signals
- Pass/fail evidence comes from assertions such as `test -f ta$(EXEEXT)`; `test -f tb$(EXEEXT)`; `$FGREP 'tparse.h' Makefile.in # For debugging.`; `test $($FGREP -c 'tparse.h:' Makefile.in) -eq 1`.
- Successful `make` or `run_make` execution is combined with explicit file/content checks, so correctness is measured behaviorally rather than by command exit status alone.
- A clean `./configure` run is part of the acceptance criteria whenever substituted outputs or generated headers are involved.
