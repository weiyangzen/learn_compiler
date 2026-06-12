# Research: sources/automake/t/py-compile-basic.sh

## Purpose
Test more basic functionalities of the 'py-compile' script, with "believable" python sources. See also related test 'py-compile-basic2.sh'.

This file acts as a focused Automake regression or behavior test rather than reusable library code; its job is to build a tiny fixture, drive the toolchain, and confirm that the targeted edge case stays stable.

## Important APIs/Data Structures
- Shell/test harness entry points: . test-init.sh, fatal_, py_installed.
- Generated fixture files or directories observed in the script: foo.py, sub/bar.py, sub, 1/_/2/_/3/_.

## Control Flow
- Sources the common test harness and any declared environment requirements.
- Synthesizes a minimal fixture tree and build inputs such as foo.py, sub/bar.py, sub, 1/_/2/_/3/_.
- Runs the Autotools/build pipeline through grep/diff/test assertions.
- Exits on shell error paths, so any unexpected tool failure becomes a test failure.

## Dependencies
- Runtime or tool prerequisites declared or implied: python.
- External commands exercised directly: grep/diff/test assertions.
- The script also depends on shell, make, filesystem, and generated-tool behavior matching the expectations encoded in its assertions.

## Integration Points
- recursive make traversal through SUBDIRS or generated subdirectory makefiles
- Python installation and byte-compilation path logic

## Risks
- The scenario depends on external tools or interpreters being available and behaving consistently across platforms.
- Generated auxiliary files and ad hoc wrappers can hide environment-specific behavior if the harness changes.

## Test/Build Signals
- Starts from the shared shell harness via `. test-init.sh`.
