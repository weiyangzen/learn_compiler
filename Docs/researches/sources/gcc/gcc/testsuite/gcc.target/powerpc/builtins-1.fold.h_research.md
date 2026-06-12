# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-1.fold.h

## Purpose
This shared include holds a large corpus of Power8 builtin calls intended to compile successfully under folding-heavy optimization.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `vec_and`, `vec_cpsgn`, `vec_mergeh`, `vec_mergel`, `vec_andc`, `vec_nor`, `vec_or`, `vec_perm`, `vec_sel`, `vec_xor`, and 27 more.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
Control flow is mostly a long sequence of builtin expressions inside the shared harness body. Successful compilation and folding, rather than runtime behavior, are the pass criterion.

## Dependencies
Headers: `altivec.h`.

## Integration Points
The file integrates directly with the GCC testsuite harness without extra local glue.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: helper/include source.
