# Research: sources/automake/t/silent-nested-vars.sh

## Purpose
Check silent-rules mode, on 'make' implementations that do not support nested variables (Bug#9928, Bug#10237).

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, run_make.
- Autoconf/Automake macros referenced in fixtures: AM_SILENT_RULES, AC_PROG_CC, AC_OUTPUT, AM_CFLAGS, AM_V, AM_DEFAULT_V, AM_V_CC, AM_V_GEN.
- Generated fixture files or directories observed in the script: Makefile.am, foo.c, mymake, Makefile.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, foo.c, mymake, Makefile.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, grep/diff/test assertions.
- Validates outcomes with assertions including: test -f $makefile && break; test -f bar && exit 99; grep '^checking whether \./mymake supports nested variables\.\.\. no *$' \; grep '^AM_V_CC = *\$(am__v_CC_0) *$' Makefile; grep '^AM_V_GEN = *\$(am__v_GEN_0) *$' Makefile; grep 'mv ' stdout && exit 1.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- silent-rules presentation layer and tool-specific compile/link wrappers

## Risks
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
