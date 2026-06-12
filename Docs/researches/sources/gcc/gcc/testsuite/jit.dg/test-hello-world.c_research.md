# Research: sources/gcc/gcc/testsuite/jit.dg/test-hello-world.c
## Purpose
Builds the canonical minimal libgccjit example: an exported function that calls imported `printf` with a string literal and an argument.

## Important APIs/Data Structures
Uses `gcc_jit_context_new_function` for both exported and imported functions, `gcc_jit_context_new_param` for `name` and `format`, `gcc_jit_context_new_string_literal` for `"hello %s\n"`, and block helpers such as `gcc_jit_block_add_eval` and `gcc_jit_block_end_with_void_return`.

## Control Flow
`create_code` declares `hello_world`, declares variadic imported `printf`, creates a single block, injects a comment, emits the call, and returns. `verify_code` resolves the compiled symbol with `gcc_jit_result_get_code` and invokes it with `"world"`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and the host C runtime for `printf` and `fflush`.

## Integration Points
This file covers symbol import, variadic call construction, string literal emission, block comments, and host invocation of generated code.

## Risks
Variadic import signatures are a common failure point because the first parameter must be declared correctly and the call arity must match. String literal lowering and foreign symbol resolution are also under test.

## Test/Build Signals
The primary signal is successful symbol lookup and execution of the generated function. The harness checks that compilation succeeded and that the code pointer is non-null.
