# Research: sources/automake/t/primary-prefix-couples-documented-valid.sh

## Purpose
Check that the "uncommon" prefix/primary combinations used in examples in the Automake manual do not cause obvious errors. Please keep this test in sync with the automake manual.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh.
- Autoconf/Automake macros referenced in fixtures: AC_PROG_CC, AM_PROG_AR, AC_PROG_RANLIB, AC_PROG_LIBTOOL, AM_PROG_GCJ, AM_PATH_PYTHON, AC_DEFUN, AC_SUBST.
- Generated fixture files or directories observed in the script: acinclude.m4, Makefile.am.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as acinclude.m4, Makefile.am.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOMAKE, grep/diff/test assertions.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOMAKE, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts

## Risks
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
