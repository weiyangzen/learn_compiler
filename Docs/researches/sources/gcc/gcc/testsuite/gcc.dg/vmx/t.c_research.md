# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/t.c

## Purpose
This compile-only file is a declaration inventory for many scalar, pointer, and VMX vector types. It exists to support generated tests or parser coverage around AltiVec type spellings without executing any logic.

## Important APIs/data structures
- Includes `<altivec.h>` and declares global objects for `vector signed/unsigned char`, `short`, `int`, `float`, `pixel`, and `vector bool` families.
- Also declares ordinary scalar and pointer types such as `size_t`, `char *`, `float *`, and `const void *`.
- There is no function body beyond prototypes and declarations.

## Control flow
- No runtime control flow exists.
- The file's role is satisfied if all declarations parse and type-check during compilation.

## Dependencies
- Depends entirely on `altivec.h` exposing the VMX type keywords.
- No external definitions are needed because nothing is referenced or executed.

## Integration points
- Supports type-system and parser coverage for the VMX testsuite subset.
- Useful as a low-level smoke test for name lookup and type declaration acceptance.

## Risks
- Because it contains no expressions, it cannot catch semantic lowering bugs.
- It is mainly a syntax/type acceptance sentinel.

## Test/build signals
- `dg-do compile`.
- Success means clean compilation of all declarations.
