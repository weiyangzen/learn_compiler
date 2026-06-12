# Research: sources/gcc/gcc/testsuite/gcc.target/arc/mulsi3_highpart-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/mulsi3_highpart-2.c` is a runtime-focused ARC testsuite case that executes small helpers for mulsi3 highpart 2 and depends on target options such as "-O2 -mmpy-option=0 -w -save-temps".

## Important APIs/Data Structures
- Defined functions: `id, mulhigh, main`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `main` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Included headers: `<stdlib.h>`. Direct compile options: `"-O2 -mmpy-option=0 -w -save-temps"`. Skip conditions: `"ARC700 always has mpy option on" { arc700 }, "ARC600 doesn't have mpy instruction" { arc6xx }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Runtime and ABI-layout checks can fail for legitimate backend changes if register allocation, padding, or calling convention details move. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -mmpy-option=0 -w -save-temps"`.
- `dg-skip-if`: `"ARC700 always has mpy option on" { arc700 }, "ARC600 doesn't have mpy instruction" { arc6xx }`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 0 counted scans, 1 negative scans, and 0 function-body regex checks.
