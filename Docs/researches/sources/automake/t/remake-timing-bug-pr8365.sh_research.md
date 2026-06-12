# Research: sources/automake/t/remake-timing-bug-pr8365.sh

## Purpose
Test for automake bug#8365, related to Makefile remake rules. The bug is due to subtle timestamp issues and limitations in make's behavior, and is very unlikely to be triggered (we have to resort to timestamp edit hacks to consistently expose it); in any account, it is nigh to impossible to trigger it by running make by hand. Thus, fixing it would not be worth the hassle, but we prefer to keep it exposed anyway.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, fatal_, run_make.
- Autoconf/Automake macros referenced in fixtures: AC_OUTPUT, AC_SUBST.
- Generated fixture files or directories observed in the script: aclocal-wrap, automake-wrap, autoconf-wrap.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as aclocal-wrap, automake-wrap, autoconf-wrap.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, grep/diff/test assertions.
- Validates outcomes with assertions including: grep '^FOOBAR =' Makefile.in; grep '^FOOBAR *= *zardoz *$' Makefile.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts

## Risks
- The script is timestamp-sensitive; it relies on explicit sleeps or ordered rebuilds to avoid false positives or false negatives.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
