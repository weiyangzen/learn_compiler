# Research: sources/gcc/gcc/testsuite/gcc.target/bpf/jmp-1.c

## Purpose
This target-specific regression test exists to ensure jlt, jslt, jle and jsle instructions are not generated if -mjmpext is not enabled, and no 32-bit jump instructions are generated if -mjmp32 is not enabled. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `foo, bar`.
- Harness mode: `compile` with options `"-mno-jmpext -mno-jmp32 -masm=normal"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-times=14).

## Control Flow
The compiler mainly needs to lower `foo, bar`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `bpf` target backend selected by the path.

## Integration Points
The case plugs into the BPF backend, BTF/CO-RE emission paths, and DejaGnu scans that validate emitted instructions or diagnostics.

## Risks
BPF tests are sensitive to verifier constraints, pseudo-C vs normal assembly dialects, endianness, and CO-RE/BTF metadata generation. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-mno-jmpext -mno-jmp32 -masm=normal"`. Pass/fail is partly determined by dg-final assembler scans.
