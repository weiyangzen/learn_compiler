# Research: sources/automake/t/python-dist.sh

## Purpose
Test distribution of *_PYTHON files.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh.
- Autoconf/Automake macros referenced in fixtures: AM_PATH_PYTHON, AC_OUTPUT.
- Generated fixture files or directories observed in the script: Makefile.am.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- Validates outcomes with assertions including: test -f $(distdir)/python.py; test -f $(distdir)/python-dist.py; test ! -f $(distdir)/python-nodist.py; test -f $(distdir)/pkgpython.py; test -f $(distdir)/pkgpython-dist.py; test ! -f $(distdir)/pkgpython-nodist.py.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, distcheck/distdir, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- distribution checks via distdir/distcheck
- Python installation and byte-compilation path logic

## Risks
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Includes packaging or distribution validation through `distcheck` or `distdir`.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
