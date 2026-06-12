# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-cmp-sel.c

## Purpose
Acts as a vector compare and select codegen test for `vec-cmp-sel.c`, with the source comment emphasizing: Test code in simplify-rtx.c that converts.

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_cmpge`, `vec_sel`. Defined entry points/helpers: `foo`. Headers directly named by the file: `altivec.h`.

## Control Flow
There is little runtime control flow; the file mainly provides a compact expression that forces a specific optimizer or code-generator path, then relies on post-build scans to validate it.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-options "-maltivec -O2 -mvsx" `; `dg-require-effective-target powerpc_vsx `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
Negative assembler scans are brittle: harmless instruction scheduling or mnemonic spelling changes can break the test without a semantic regression.

## Test/Build Signals
Harness mode/target gating: `dg-require-effective-target powerpc_vsx `; `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-maltivec -O2 -mvsx" `.
