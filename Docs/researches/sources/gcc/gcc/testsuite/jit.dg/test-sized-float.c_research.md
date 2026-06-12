# Research: sources/gcc/gcc/testsuite/jit.dg/test-sized-float.c
## Purpose
Tests target-dependent floating-point builtin types such as `_Float16`, `_Float32`, `_Float64`, and `__float128`, while gracefully falling back when a target does not support them.

## Important APIs/Data Structures
Defines host `struct float_zoo` and builds a matching JIT struct using fields selected from `GCC_JIT_TYPE_FLOAT16`, `FLOAT32`, `FLOAT64`, and `FLOAT128` when `gcc_jit_target_info_supports_target_dependent_type` reports support. Uses `gcc_jit_context_get_target_info` and `gcc_jit_context_new_rvalue_from_double`.

## Control Flow
`create_code` acquires target info from a separate context, chooses the best available JIT type for each field, builds `float_zoo`, emits `test_float_types(struct float_zoo *z)`, and stores `3.141` into each field. `verify_code` calls the generated function, checks host field values for supported types, and also checks reported JIT type sizes against host `sizeof`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, host floating types, and target-info reflection APIs.

## Integration Points
This connects target-capability queries to type selection, struct layout, generated stores, and reflection on resulting type sizes.

## Risks
Target-dependent types can vary widely by architecture and compiler configuration. Separate info-context acquisition also means support detection must stay consistent with the compiling context.

## Test/Build Signals
Signals include runtime field-value checks for supported float kinds and size-equality checks between JIT type metadata and host `sizeof` results.
