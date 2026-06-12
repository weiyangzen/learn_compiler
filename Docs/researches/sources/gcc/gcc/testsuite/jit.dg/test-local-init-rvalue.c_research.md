# Research: sources/gcc/gcc/testsuite/jit.dg/test-local-init-rvalue.c
## Purpose
Exercises constructor rvalues for locals rather than globals, including aggregate returns, local reassignment, function-call arguments, array-valued locals, and circular aggregate references.

## Important APIs/Data Structures
Creates JIT types for `struct fi`, `struct bar`, array `int[50]`, `union ubar`, and an opaque linked-list-like local type. The core APIs are `gcc_jit_context_new_struct_constructor`, `gcc_jit_context_new_array_constructor`, `gcc_jit_function_new_local`, aggregate assignment, and returning aggregate lvalues as rvalues.

## Control Flow
`create_code` emits a matrix of small exported functions: scalar baseline helpers, functions returning constructed structs, functions reassigning locals with new constructors, functions passing aggregate constructors as call arguments, functions assigning aggregate constructors through pointers, and functions returning array or struct locals. `verify_code` resolves these symbols and checks that the aggregate contents and side effects match the intended values.

## Dependencies
Depends on `libgccjit.h` and `harness.h`; the file itself only needs `stdio.h` besides those APIs.

## Integration Points
This test connects constructor creation to multiple consumers: local stores, function calls, returns, and pointer-based writes. It also covers interaction between aggregate constructors and recursive local types.

## Risks
Aggregate temporaries are sensitive to lifetime, copy semantics, field ordering, and zero-fill behavior. Returning arrays and handling circular local aggregates are especially good ICE and miscompilation detectors.

## Test/Build Signals
The file has real runtime verification, not just compile success. It exercises many generated entry points and checks concrete returned fields and initialized array elements.
