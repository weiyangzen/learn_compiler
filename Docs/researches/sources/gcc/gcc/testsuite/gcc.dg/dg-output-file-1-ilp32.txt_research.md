# Research: sources/gcc/gcc/testsuite/gcc.dg/dg-output-file-1-ilp32.txt

## Purpose
Golden output file used by `dg-output-file` expectations in the testsuite.

## Important APIs/Data Structures
- Literal expected text lines; the file contains 3 lines of canonical output.

## Control Flow
No code executes here. The DejaGnu harness compares the runtime stdout of the paired C test against this file when the target selector chooses it.

## Dependencies
- Depends on the `dg-output-file` directive in the matching `.c` test.

## Integration Points
- Consumed by sources/gcc/gcc/testsuite/gcc.dg/dg-output-file-1.c.

## Risks
- Any text drift breaks the harness even when the executable behavior is otherwise correct.
- Target-selection mistakes can make the wrong golden file look like a runtime regression.

## Test/Build Signals
- Expected-output file only; no compilation unit of its own.
- Contains the architecture-specific stdout text for `dg-output-file-1-ilp32.txt`.
