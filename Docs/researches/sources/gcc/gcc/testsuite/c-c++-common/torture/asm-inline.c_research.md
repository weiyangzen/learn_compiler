# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/asm-inline.c

## Purpose
- Exercises compile-time behavior and expected optimizer or diagnostic results.

## Important APIs/Data Structures
- Locally defined functions: `f`, `f0`, `f1`, `f2`, `f3`, `fg`, `fg0`, `fg1`, `fg2`, `fg3`, `g`, `g0`, ....
- Inline or top-level low-level constructs appear via `asm`.

## Control Flow
- Local function flow summary: `f`: calls `asm`. `f0`: calls `f`. `f1`: calls `f`. `f2`: calls `f`. `f3`: calls `f`. `fg`: calls `goto`. `fg0`: calls `fg`. `fg1`: calls `fg`.

## Dependencies
- Target/harness gating appears via directives such as `dg-skip-if "" { *-*-*`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do compile`; `dg-skip-if "" { *-*-*`; `dg-final { scan-assembler-times "w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w" 2`; `dg-final { scan-assembler-times "x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x" 8`.
- Success is tied to textual scans of dumps/assembly/RTL rather than only compilation success: `dg-final { scan-assembler-times "w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w" 2`; `dg-final { scan-assembler-times "x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x" 8`.

## Risks
- Dump/assembly scan expectations are brittle against optimizer reshaping, pass renaming, or target-specific formatting changes.
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `compile`.
- Post-build checks: `dg-final { scan-assembler-times "w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w.w" 2`; `dg-final { scan-assembler-times "x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x.x" 8`.
- Environment gating: `dg-skip-if "" { *-*-*`.
