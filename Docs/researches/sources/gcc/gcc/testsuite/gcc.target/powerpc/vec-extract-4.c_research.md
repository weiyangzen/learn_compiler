# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vec-extract-4.c

## Purpose
Acts as a vector element extraction regression test for `vec-extract-4.c`, checking that GCC accepts the source and preserves the intended PowerPC-specific behavior.

## Important APIs/Data Structures
Key builtins/intrinsics: `vec_extract`. Defined entry points/helpers: `foo`. Important macros/templates: `ELEMENT`, `ELEMENT`. Headers directly named by the file: `altivec.h`.

## Control Flow
There is little runtime control flow; the file mainly provides a compact expression that forces a specific optimizer or code-generator path, then relies on post-build scans to validate it.

## Dependencies
Source-level dependencies come from `altivec.h`. DejaGnu directives constrain execution/compilation via `dg-options "-O2 -mdejagnu-cpu=power9 -mvsx" `; `dg-require-effective-target powerpc_vsx `.

## Integration Points
The source reaches GCC target builtins/intrinsics directly, so frontend headers, builtin expansion, and PowerPC machine descriptions all participate.

## Risks
Negative assembler scans are brittle: harmless instruction scheduling or mnemonic spelling changes can break the test without a semantic regression.

## Test/Build Signals
Harness mode/target gating: `dg-require-effective-target powerpc_vsx `. Key build flags come from `dg-options "-O2 -mdejagnu-cpu=power9 -mvsx" `.
