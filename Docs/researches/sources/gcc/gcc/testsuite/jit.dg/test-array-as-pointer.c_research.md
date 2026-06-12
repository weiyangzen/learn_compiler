# Research: sources/gcc/gcc/testsuite/jit.dg/test-array-as-pointer.c

## Purpose
This runtime testcase verifies that a JIT-created array global can decay to a pointer argument when passed to an imported C function such as `snprintf`.

## Important APIs/Data Structures
- Global char array `test_buffer` created with `gcc_jit_context_new_global` and `gcc_jit_context_new_array_type`.
- Imported variadic declaration for `snprintf`.
- Generated exported function `test_of_array_as_pointer(const char *name)`.
- Buffer size constant `BUFFER_SIZE` and string-format verification in `verify_code`.

## Control Flow
- `create_code` builds the imported `snprintf` declaration and the generated function.
- The function calls `snprintf(test_buffer, BUFFER_SIZE, "hello %s", name)` and returns void.
- `verify_code` invokes the generated function with `"world"` and checks that the global buffer contains `hello world`.

## Dependencies
- Depends on libgccjit array/global/call APIs and `harness.h`.
- Relies on native `snprintf` semantics from the C library.

## Integration Points
- Exercises implicit array-to-pointer usage in generated calls, which is a common FFI pattern.
- Also validates global-data access through `gcc_jit_result_get_global` in the verifier.

## Risks
- Variadic imported function declarations are error-prone in JIT APIs.
- Buffer size and null termination depend on correct argument typing and array decay behavior.

## Test/Build Signals
- Runtime success is the correct final string in the JIT-created global buffer.
- This is a concrete integration test between JIT IR, C varargs, and global storage.
