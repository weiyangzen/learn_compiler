# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512bf16-vcvtne2ps2bf16-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512bf16-vcvtne2ps2bf16-1.c` is a compile-only AVX-512BF16 intrinsic/code-generation test for 16 vcvtne2ps2bf16 1. It verifies that GCC lowers the source pattern to the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `avx512bf16_test`.
- Builtins or intrinsics under test: `_mm512_cvtne2ps_pbh`, `_mm512_mask_cvtne2ps_pbh`, `_mm512_maskz_cvtne2ps_pbh`.
- Vector, mask, or lane-oriented types referenced: `__m512bh`, `__m512`, `__mmask32`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`avx512bf16_test`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Included headers: `<immintrin.h>`. Direct compile options: `"-mavx512bf16 -O2"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX-512BF16. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mavx512bf16 -O2"`.
- `dg-final` and related checks: 3 parsed final directives; 0 raw assembler scans; 3 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
