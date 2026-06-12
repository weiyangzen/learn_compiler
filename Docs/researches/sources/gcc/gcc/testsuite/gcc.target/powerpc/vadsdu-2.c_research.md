# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vadsdu-2.c

## Purpose
Acts as a vector absolute-difference builtin/codegen test for `vadsdu-2.c`, with the source comment emphasizing: This test should succeed on both 32- and 64-bit configurations..

## Important APIs/Data Structures
Key builtins/intrinsics: `__builtin_vec_vadu`. Defined entry points/helpers: `doAbsoluteDifferenceUnsignedShort`. Notable file-scope data: `source_1 = *p;` `source_2 = *q;`. Headers directly named by the file: `altivec.h`.

## Control Flow
There is little runtime control flow; the file mainly provides a compact expression that forces a specific optimizer or code-generator path, then relies on post-build scans to validate it.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-do compile `; `dg-options "-mdejagnu-cpu=power9 -mvsx" `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
The main risk is target specificity: the test only has value when the selected PowerPC subtarget exposes the intended builtin, ABI rule, or optimizer pattern.

## Test/Build Signals
Harness mode/target gating: `dg-do compile `; `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-mdejagnu-cpu=power9 -mvsx" `.
