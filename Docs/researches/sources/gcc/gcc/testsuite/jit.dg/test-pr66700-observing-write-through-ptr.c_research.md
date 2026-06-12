# Research: sources/gcc/gcc/testsuite/jit.dg/test-pr66700-observing-write-through-ptr.c
## Purpose
Regression test for observing a write performed by an imported function through a pointer argument.

## Important APIs/Data Structures
Declares imported host function `write_back_through_ptr(double *d)` and generates exported `test_caller_of_write_back_through_ptr`. Key APIs are imported function declaration, local creation for `d`, address-taking with `gcc_jit_lvalue_get_address`, and returning the local after the call.

## Control Flow
`create_code` initializes local `d` to `4.0`, passes `&d` to the imported function, and returns `d`. The host implementation overwrites `*d` with `5.6`. `verify_code` calls the generated function and checks that the returned value reflects the host-side mutation.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and a host-defined helper function in the same file.

## Integration Points
This integrates generated code with host callbacks and specifically verifies that aliasing and call-side memory effects are observed by subsequent reads.

## Risks
If the call is treated as side-effect free or if the local is cached incorrectly across the call, the function would return the stale `4.0` value. This is a classic call-clobber/alias analysis regression point.

## Test/Build Signals
The runtime signal is the returned `double` value, which must be exactly the host-written `5.6`.
