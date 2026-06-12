# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvpermi_q-opt.c

## Purpose
This file is a compile-only optimizer test for `__lasx_xvpermi_q`. It does not validate numerical results directly; instead, it verifies that specific immediate arguments lead GCC to emit or omit `xvpermi.d` in expected cases and avoid redundant load patterns in the generated assembly.

## Important APIs/data structures
- `__m256i` is the parameter and return type of the generated test functions.
- `__lasx_xvpermi_q` is the only intrinsic under inspection.
- The `TEST_FUNC(imm)` macro generates one function per immediate.
- DejaGNU `scan-assembler-not` and `scan-assembler-times` directives are the effective assertion mechanism.

## Control flow
There is no runtime control flow. The macro expands into eight small functions, each returning `__lasx_xvpermi_q(op0, op1, imm)`. After compilation, DejaGNU scans the emitted assembly for each function label and checks whether `xvpermi.d` appears exactly once or not at all depending on the immediate. Immediates `0x10` and `0x32` are expected to optimize away the permutation instruction, while the others still require one `xvpermi.d`.

## Dependencies
- `lasxintrin.h` for the intrinsic declaration.
- DejaGNU directives:
  - `dg-do compile`
  - `dg-options "-O3 -mlasx -ftree-vectorize"`
  - `dg-final` scan rules for assembler inspection.
- The test depends on stable function labels and predictable backend output formatting.

## Integration points
This file integrates with GCC's optimization pipeline rather than the runtime assertion harness. It checks the frontend builtin, middle-end optimization, and backend instruction selection together by constraining the final assembler for constant-immediate `xvpermi_q` calls.

## Risks
- The test is regex-based, so harmless assembler formatting changes can break it.
- It proves code shape for only eight immediates and does not execute the functions.
- The expectations are tied to a specific optimization strategy; backend improvements or alternative but correct lowering could require test updates.

## Test/build signals
- Explicit compile-only directive: `/* { dg-do compile } */`.
- Optimization/build flags: `-O3 -mlasx -ftree-vectorize`.
- Success signal: `scan-assembler-not` and `scan-assembler-times` patterns all match the generated assembly.
