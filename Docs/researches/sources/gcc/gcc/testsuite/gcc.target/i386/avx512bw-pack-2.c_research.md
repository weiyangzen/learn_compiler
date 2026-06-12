# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512bw-pack-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512bw-pack-2.c` is a compile-only AVX-512BW intrinsic/code-generation test for pack 2. It verifies that GCC lowers the source pattern to the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`.
- Builtins or intrinsics under test: `_mm_packs_epi16`, `_mm_packs_epi32`, `_mm_packus_epi16`, `_mm_packus_epi32`, `_mm256_packs_epi16`, `_mm256_packs_epi32`, `_mm256_packus_epi16`, `_mm256_packus_epi32`.
- Vector, mask, or lane-oriented types referenced: `__m128i`, `__m256i`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Included headers: `<x86intrin.h>`. Direct compile options: `"-O2 -mavx512vl -mavx512bw"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX-512BW. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile { target { ! ia32 } }`.
- `dg-options`: `"-O2 -mavx512vl -mavx512bw"`.
- `dg-final` and related checks: 8 parsed final directives; 0 raw assembler scans; 8 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
