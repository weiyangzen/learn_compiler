# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vpcmpgtq-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vpcmpgtq-1.c` is a compile-only AVX2 intrinsic/code-generation test for vpcmpgtq 1. It verifies that GCC lowers the source pattern to the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `avx2_test`.
- Builtins or intrinsics under test: `_mm256_cmpgt_epi64`.
- Vector, mask, or lane-oriented types referenced: `__m256i`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`avx2_test`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Included headers: `<immintrin.h>`. Direct compile options: `"-mavx2 -O2 -fno-fuse-ops-with-volatile-access"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mavx2 -O2 -fno-fuse-ops-with-volatile-access"`.
- `dg-final` and related checks: 1 parsed final directives; 1 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
