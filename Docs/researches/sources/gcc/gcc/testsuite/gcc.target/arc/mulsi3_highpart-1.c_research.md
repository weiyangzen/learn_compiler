# Research: sources/gcc/gcc/testsuite/gcc.target/arc/mulsi3_highpart-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/mulsi3_highpart-1.c` is a runtime-focused ARC testsuite case that executes small helpers for mulsi3 highpart 1 and depends on target options such as "-save-temps -O2".

## Important APIs/Data Structures
- Defined functions: `id, mulhigh, main`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `main` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `<stdlib.h>`. Direct compile options: `"-save-temps -O2"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Runtime and ABI-layout checks can fail for legitimate backend changes if register allocation, padding, or calling convention details move.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-save-temps -O2"`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 0 counted scans, 0 negative scans, and 0 function-body regex checks.
