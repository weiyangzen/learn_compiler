# Research: sources/gcc/gcc/testsuite/gcc.target/csky/cse-cc.c

## Purpose
This target-specific regression test exists to test that the two comparisons are combined. This was formerly handled by a no-longer-present target-specific pass and is now supposed to be handled by generic CSE. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `func`.
- Harness mode: `compile` with options `none`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-times=1).

## Control Flow
The compiler mainly needs to lower `func`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `csky` target backend selected by the path.

## Integration Points
The case integrates with the C-SKY backend, cpu/fpu option parsing, and dg-final scans that lock in backend instruction selection.

## Risks
C-SKY cases are sensitive to selected core/FPU features, hard-vs-soft float ABI, and exact opcode naming in assembly output. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Pass/fail is partly determined by dg-final assembler scans.
