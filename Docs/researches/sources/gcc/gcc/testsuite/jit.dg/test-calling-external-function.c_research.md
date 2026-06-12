# Research: sources/gcc/gcc/testsuite/jit.dg/test-calling-external-function.c

## Purpose
This runtime testcase checks that JIT-generated code can call an imported external C function with computed integer arguments.

## Important APIs/Data Structures
- Imported function declaration `called_function(int i, int j, int k)`.
- Generated exported function `test_caller(int a)`.
- Native static array `called_with[3]` records the actual arguments received by the host implementation.

## Control Flow
- `create_code` declares the imported callee, builds a generated caller, computes `a*3`, `a*4`, and `a*5`, and emits a call.
- Native `called_function` writes its arguments into `called_with`.
- `verify_code` resolves `test_caller`, invokes it with `5`, and checks the recorded values.

## Dependencies
- Depends on libgccjit imported-function call support and `harness.h`.
- Uses the native host implementation of `called_function` in the same translation unit.

## Integration Points
- Fundamental FFI smoke test for JIT-to-host function calls.
- Complements the function-pointer testcase by covering named imported symbols.

## Risks
- ABI mismatches in argument passing would show up here immediately.
- The test is limited to `int` arguments and one void-return function, so it is narrow but precise.

## Test/Build Signals
- Runtime pass requires all three recorded arguments to equal `15`, `20`, and `25`.
- Successful symbol retrieval and execution of the generated caller are explicit checks.
