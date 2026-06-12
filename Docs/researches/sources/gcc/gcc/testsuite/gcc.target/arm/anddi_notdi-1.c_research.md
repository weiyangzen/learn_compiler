# Research: sources/gcc/gcc/testsuite/gcc.target/arm/anddi_notdi-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arm/anddi_notdi-1.c` is a runtime-focused ARM testsuite case that executes small helpers for anddi notdi 1 and depends on target options such as "-O2 -fno-inline --save-temps".

## Important APIs/Data Structures
- Defined functions: `anddi_di_notdi, anddi_di_notzesidi, anddi_notdi_zesidi, anddi_di_notsesidi, main`.
- Named data structures or aliases: `s64int, s32int, u64int, u32int`.

## Control Flow
The test has an execution path rather than only a compile pass. It enters `main` and then runs straight-line helper logic before signaling success via normal return or failure via the local harness.

## Dependencies
Direct compile options: `"-O2 -fno-inline --save-temps"`.

## Integration Points
Its main integration point is the ARM backend, especially ABI lowering, ACLE expansion, and target-option gating. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Runtime and ABI-layout checks can fail for legitimate backend changes if register allocation, padding, or calling convention details move.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -fno-inline --save-temps"`.
- `dg-final` checks: 2 parsed directives, including 2 raw scans, 2 counted scans, 0 negative scans, and 0 function-body regex checks.
