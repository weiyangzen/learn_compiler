# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vcond-fp.c

## Purpose
Acts as a floating-point vector conditional codegen test for `vcond-fp.c`, with the source comment emphasizing: Test we use xvcmpge[sd]p rather than xvcmpeq[sd]p and xvcmpgt[sd]p.

## Important APIs/Data Structures
Key builtins/intrinsics: `__builtin_islessequal`. Important macros/templates: `UNGT`, `LE`, `TEST_VECT`, `TEST`.

## Control Flow
There is little runtime control flow; the file mainly provides a compact expression that forces a specific optimizer or code-generator path, then relies on post-build scans to validate it.

## Dependencies
DejaGnu directives constrain execution/compilation via `dg-require-effective-target powerpc_vsx `; `dg-options "-O2 -ftree-vectorize -fno-vect-cost-model" `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
Negative assembler scans are brittle: harmless instruction scheduling or mnemonic spelling changes can break the test without a semantic regression.

## Test/Build Signals
Harness mode/target gating: `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-O2 -ftree-vectorize -fno-vect-cost-model" `.
