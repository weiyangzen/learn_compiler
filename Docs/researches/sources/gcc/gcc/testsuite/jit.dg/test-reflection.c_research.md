# Research: sources/gcc/gcc/testsuite/jit.dg/test-reflection.c
## Purpose
Provides broad coverage of libgccjit reflection APIs for functions, scalar types, aligned/qualified types, vector types, pointer types, function-pointer types, struct introspection, and array introspection.

## Important APIs/Data Structures
Important reflection APIs include `gcc_jit_context_get_builtin_function`, `gcc_jit_function_get_param_count`, `gcc_jit_function_get_return_type`, `gcc_jit_type_is_bool`, `gcc_jit_type_is_integral`, `gcc_jit_type_get_aligned`, `gcc_jit_type_unqualified`, `gcc_jit_type_get_vector`, `gcc_jit_type_dyncast_vector`, `gcc_jit_type_is_pointer`, `gcc_jit_context_new_function_ptr_type`, `gcc_jit_type_dyncast_function_ptr_type`, `gcc_jit_struct_get_field_count`, and `gcc_jit_type_dyncast_array`.

## Control Flow
`create_code` does nothing. `verify_code` performs a long sequence of reflection queries on builtins and synthesized types, asserting parameter counts, return types, type predicates, vector unit counts, function pointer signature details, struct field retrieval, and array element type recovery.

## Dependencies
Depends on `libgccjit.h` and `harness.h`.

## Integration Points
This file is a concentrated reflection test suite rather than a code-generation case. It validates many API contracts used by external tooling and higher-level wrappers.

## Risks
Reflection regressions can silently break downstream tools even if code generation still works. Because this file touches many type kinds, it is good at catching partial metadata drift.

## Test/Build Signals
The signal is the full set of `CHECK_*` assertions over reflected objects. There is no generated function execution beyond obtaining context metadata.
