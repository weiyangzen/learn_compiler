# Research: sources/automake/t/preproc-errmsg.sh

## Purpose
Tests error messages when '%reldir%' and '%canon_reldir%' substitutions (and their shorthands '%D%' and '%C%') are involved.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, AUTOMAKE_fails.
- Autoconf/Automake macros referenced in fixtures: AC_PROG_CC, AC_PROG_RANLIB, AM_PROG_AR.
- Generated fixture files or directories observed in the script: Makefile.am, sub/local.mk, sub/sub2/more.mk, expected, sub, sub/sub2.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, sub/local.mk, sub/sub2/more.mk, expected, sub, sub/sub2.
- Runs the Autotools/build pipeline through $ACLOCAL, grep/diff/test assertions.
- Validates outcomes with assertions including: diff expected obtained.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles
- preprocessing of included make fragments through %reldir% and %canon_reldir%

## Risks
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
