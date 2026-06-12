# Research: sources/gcc/gcc/testsuite/jit.dg/test-returning-function-ptr.c
## Purpose
Checks that generated code can take a function address, store it in a local function-pointer variable, return it, and later call through the returned pointer.

## Important APIs/Data Structures
Declares imported host callback `internally_called_function(int,int,int)`, emits generated helper `internal_test_caller`, defines a JIT function-pointer type with `gcc_jit_context_new_function_ptr_type`, and emits `get_test_caller` returning that pointer.

## Control Flow
`create_code` first emits `internal_test_caller(a)` that forwards `a*3`, `a*4`, and `a*5` to the imported function. It then emits `get_test_caller`, creates local `p`, assigns `internal_test_caller`’s address into it, and returns `p`. `verify_code` resolves `get_test_caller`, obtains the returned function pointer, invokes it with `5`, and checks the host-recorded arguments.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and a host-side tracking array `called_with`.

## Integration Points
This connects function-address materialization, first-class function-pointer types, local variable storage of code pointers, and indirect calls back into the host.

## Risks
Function-pointer ABI and code-address typing are sensitive areas, especially when a generated function returns a pointer to another generated function that then calls an imported symbol.

## Test/Build Signals
The runtime signal is that the imported host callback receives `15`, `20`, and `25` after indirect invocation through the returned pointer.
