# Research: sources/gcc/gcc/testsuite/jit.dg/test-pointer_size.c
## Purpose
Verifies runtime reflection on pointer type size, specifically that pointers are 8 bytes on the targeted platform and that `int *` and `void *` sizes agree.

## Important APIs/Data Structures
Uses `gcc_jit_context_get_type`, `gcc_jit_type_get_pointer`, and `gcc_jit_type_get_size` on reflected JIT types rather than generated code.

## Control Flow
`create_code` is intentionally empty. `verify_code` constructs `int *` and `void *` type objects from the context, reads their sizes, checks the expected `8`, and confirms both pointer types report the same size.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and `assert.h`. The dejagnu header restricts the test to `x86_64`.

## Integration Points
This is a reflection-path test for libgccjit’s type metadata, independent of generated functions.

## Risks
Incorrect target-size plumbing would break both size computation and any generated code relying on layout. The hard-coded `8` makes the test intentionally architecture-specific.

## Test/Build Signals
The only signal is the verification pass over type sizes; no generated symbol lookup is required.
