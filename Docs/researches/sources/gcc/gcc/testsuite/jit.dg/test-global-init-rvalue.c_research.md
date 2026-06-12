# Research: sources/gcc/gcc/testsuite/jit.dg/test-global-init-rvalue.c
## Purpose
Exercises `gcc_jit_global_set_initializer_rvalue` with aggregate rvalues, especially nested struct, union, array, scalar, and qualified global initializers.

## Important APIs/Data Structures
Defines local JIT aggregate types such as `struct fi`, `struct bar`, and `union ubar`. The key APIs are `gcc_jit_context_new_struct_type`, `gcc_jit_context_new_union_type`, `gcc_jit_context_new_struct_constructor`, `gcc_jit_context_new_union_constructor`, `gcc_jit_context_new_array_constructor`, and `gcc_jit_global_set_initializer_rvalue`.

## Control Flow
`create_code` builds the aggregate types once and then emits many globals covering designated-field constructors, positional constructors, zero-initialization via null value arrays, nested aggregate constants, arithmetic expressions in initializers, and union-first-field fallback. `verify_code` uses `gcc_jit_result_get_global` and host-side checks to confirm the compiled initial values.

## Dependencies
Depends on `libgccjit.h` for construction APIs and `harness.h` for `CHECK_*` helpers. Host-side validation also uses `stdio.h` and `string.h`.

## Integration Points
Integrates with the harness compile/verify lifecycle and specifically probes constant-folding and aggregate lowering in libgccjit-generated globals.

## Risks
This file stresses edge cases around null constructor entries, field-order matching, nested aggregate emission, qualified global types, and expression folding inside static initializers. Regressions would likely surface as verifier failures, wrong bytes in globals, or compile-time ICEs.

## Test/Build Signals
Runtime verification is substantive: the test reads back named globals from the JIT result and checks scalar fields, aggregate contents, and zero-initialized cases. Successful compilation alone is not sufficient here.
