# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512bf16vl-vcvtneps2bf16-1b.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512bf16vl-vcvtneps2bf16-1b.c` is a compile-only AVX-512BF16VL intrinsic/code-generation test for 16vl vcvtneps2bf16 1b. It verifies that GCC lowers the source pattern to the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `avx512bf16_test`.
- Builtins or intrinsics under test: `_mm256_cvtneps_pbh`, `_mm256_mask_cvtneps_pbh`, `_mm256_maskz_cvtneps_pbh`, `_mm_cvtneps_pbh`, `_mm_mask_cvtneps_pbh`, `_mm_maskz_cvtneps_pbh`.
- Vector, mask, or lane-oriented types referenced: `__m128bh`, `__m128`, `__m256`, `__mmask8`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`avx512bf16_test`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Included headers: `<immintrin.h>`. Direct compile options: `"-mavx512bf16 -mavx512vl -mavxneconvert -O2 -fno-fuse-ops-with-volatile-access"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX-512BF16VL. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mavx512bf16 -mavx512vl -mavxneconvert -O2 -fno-fuse-ops-with-volatile-access"`.
- `dg-final` and related checks: 6 parsed final directives; 0 raw assembler scans; 6 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
