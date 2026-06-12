# Research: sources/gcc/gcc/testsuite/jit.dg/test-tls.c
## Purpose
Checks thread-local storage metadata on a generated global and verifies that generated code can read and write it.

## Important APIs/Data Structures
Creates exported global `foo`, marks it with `gcc_jit_lvalue_set_tls_model(..., GCC_JIT_TLS_MODEL_GLOBAL_DYNAMIC)`, and emits exported `test_using_tls`.

## Control Flow
`create_code` creates TLS global `foo`, emits a function that assigns `42` to it and returns its value, and ends. `verify_code` resolves the function, calls it, checks the return value, then retrieves global `foo` from the result and checks that dereferencing it yields `42`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and standard headers.

## Integration Points
This covers variable metadata, generated code access to TLS storage, and host-side access to the resulting global pointer.

## Risks
TLS model handling is backend- and platform-sensitive. Incorrect lowering could affect either the generated access sequence or the host-side `get_global` view.

## Test/Build Signals
Signals are runtime correctness of both the function return value and the retrieved global’s stored value.
