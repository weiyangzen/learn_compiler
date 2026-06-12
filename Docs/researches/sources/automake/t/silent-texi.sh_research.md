# Research: sources/automake/t/silent-texi.sh

## Purpose
Check texinfo rules in silent-rules mode.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, run_make.
- Autoconf/Automake macros referenced in fixtures: AC_OUTPUT.
- Generated fixture files or directories observed in the script: Makefile.am, foo.texi, sub/zardoz.texi, sub.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as Makefile.am, foo.texi, sub/zardoz.texi, sub.
- Runs the Autotools/build pipeline through $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, grep/diff/test assertions.
- Validates outcomes with assertions including: grep '^ DVIPS foo\.ps$' stdout; grep '^ MAKEINFO foo\.html$' stdout; grep '^ TEXI2DVI foo\.dvi$' stdout; grep '^ TEXI2PDF foo\.pdf$' stdout; grep '^ DVIPS sub/zardoz.ps$' stdout; grep '^ MAKEINFO sub/zardoz.html$' stdout.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: 'makeinfo tex texi2dvi dvips'.
- External commands exercised directly: $ACLOCAL, $AUTOCONF, $AUTOMAKE, ./configure, $MAKE, run_make, grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- Autoconf/Automake bootstrap and regeneration flow
- configure-generated build tree and produced Makefile/Makefile.in artifacts
- recursive make traversal through SUBDIRS or generated subdirectory makefiles
- silent-rules presentation layer and tool-specific compile/link wrappers

## Risks
- Behavior differs between GNU make and non-GNU make, so the test contains split code paths or intentionally weaker assertions.
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Assertions are mostly black-box checks over generated files and command output, so failures localize symptoms more than exact root causes.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
- Bootstraps with Autotools tools before exercising the generated build system.
- Uses `./configure` and `make` as the main execution boundary.
- Self-checks rely on `grep`, `diff`, `test`, or helper counters rather than bespoke parsers.
