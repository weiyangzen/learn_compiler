# Research: sources/gcc/gcc/testsuite/gcc.target/i386/gfni-5.c

## Purpose
This file validates GFNI code generation on x86 under `-O2 -msse2 -mgfni`. It feeds GF(2^8) affine or multiply operations through intrinsics or builtins and relies on precise assembler regexes to confirm that the requested instruction forms and mask variants appear.

## Important APIs/data structures
Locally defined routines: `test16a, test16b`. Compiler builtins: `__builtin_ia32_vgf2p8affineqb_v16qi`. Attributes that steer backend behavior: `vector_size(16)`.

## Control flow
The file keeps runtime control flow nearly trivial on purpose. GCC is expected to compile one focused construct, and DejaGnu then inspects emitted assembly, diagnostics, or dump files to decide whether the optimization or backend rule fired.

## Dependencies
Externally provided symbols or callbacks: `volatile, __builtin_ia32_vgf2p8affineqb_v16qi`. Compiler-provided operations under test: `__builtin_ia32_vgf2p8affineqb_v16qi`.

## Integration points
The primary integration point is DejaGnu: directives select the target, compiler flags, and final pattern checks that connect this source file to GCC’s regression suite. The backend-facing contract is visible in the final scan clauses, which look for `gf2p8affineqb\[ \t].*\\(, gf2p8affineqb\[ \t].*%xmm.*%xmm`. Compiler-option integration is explicit through `-O2 -msse2 -mgfni`.

## Risks
The test is tightly coupled to exact backend code shape. Small instruction-selection, register-allocation, assembler-syntax, or target-default changes can break the regex-based expectations even when user-visible semantics remain correct.

## Test/build signals
DejaGnu mode: `compile`. Build options: `-O2 -msse2 -mgfni`. Final checks: `/* { dg-final { scan-assembler-times "gf2p8affineqb\[ \t].*\\(" 1 } } */, /* { dg-final { scan-assembler-times "gf2p8affineqb\[ \t].*%xmm.*%xmm" 1 } } */`.
