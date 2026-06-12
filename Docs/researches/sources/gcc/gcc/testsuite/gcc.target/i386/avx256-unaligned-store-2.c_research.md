# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx256-unaligned-store-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx256-unaligned-store-2.c` is a compile-only AVX2 GCC i386 code-generation regression test for unaligned store 2. It relies on DejaGnu directives and backend scans to lock down the emitted instruction sequence.

## Important APIs/Data Structures
- Defined functions: `avx_test`.
- Preprocessor macros: `N`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`avx_test`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Direct compile options: `"-O3 -mtune-ctrl=sse_typeless_stores -dp -mavx -mavx256-split-unaligned-store -mno-prefer-avx128 -fno-tree-loop-distribute-patterns"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes. Negative assembly scans can fail because of benign mnemonic aliases or newly introduced alternative encodings.

## Test/Build Signals
- `dg-do`: `compile { target { ! ia32 } }`.
- `dg-options`: `"-O3 -mtune-ctrl=sse_typeless_stores -dp -mavx -mavx256-split-unaligned-store -mno-prefer-avx128 -fno-tree-loop-distribute-patterns"`.
- `dg-final` and related checks: 3 parsed final directives; 2 raw assembler scans; 0 counted assembler scans; 1 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
