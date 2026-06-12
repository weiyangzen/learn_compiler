# Research: sources/gcc/gcc/rust/rust-gcc.cc

## Purpose
Provides the concrete GCC GENERIC/GIMPLE backend implementation for the Rust frontend. It turns frontend-lowered concepts into GCC `tree` nodes for types, constants, expressions, statements, scopes, variables, functions, and final global definition emission.

## Important APIs/data structures
- Variable wrappers:
  - `Bvariable::get_tree`, `Bvariable::error_variable`
  - `LocalVariable::get_tree`, `LocalVariable::error_variable`
- Backend bootstrap and utilities:
  - `Backend::init`
  - `Backend::debug`
  - `Backend::get_identifier_node`
- Type builders:
  - `wchar_type`, `get_pointer_size`, `raw_str_type`
  - `integer_type`, `float_type`, `pointer_type`, `reference_type`, `immutable_type`
  - `function_type`, `function_type_variadic`, `function_ptr_type`
  - `struct_type`, `union_type`, `fill_in_fields`
  - `array_type`, `fill_in_array`, `named_type`
  - `type_size`, `type_alignment`, `type_field_alignment`, `type_field_offset`
- Expression builders:
  - constants and `zero_expression`
  - `convert_expression`, `convert_tree`
  - arithmetic/comparison/lazy boolean builders
  - `arithmetic_or_logical_expression_checked`
  - `constructor_expression`, `array_constructor_expression`, `array_initializer`
  - `array_index_expression`, `slice_index_expression`, `call_expression`
- Statement/control builders:
  - `init_statement`, `assignment_statement`, `return_statement`
  - `exception_handler_statement`, `if_statement`, `loop_expression`, `exit_expression`
  - `compound_statement`, `statement_list`
  - `block`, `block_add_statements`
  - `function_defer_statement`
- Symbol/declaration builders:
  - `non_zero_size_type`
  - `global_variable`, `global_variable_set_init`
  - `local_variable`, `parameter_variable`, `static_chain_variable`, `temporary_variable`
  - `label`, `label_definition_statement`, `goto_statement`, `label_address`
  - `function`, `function_set_parameters`, `write_global_definitions`
  - `lookup_field`
- Global state: `tree rust_non_zero_struct`

## Control flow
This file is organized as a large function library under `namespace Backend`.

High-level flow:
1. Frontend code calls type constructors to build GCC-compatible representations.
2. Lowering code composes expressions/statements using tree builders.
3. Scope and symbol helpers create blocks, locals, temporaries, labels, and functions.
4. `write_global_definitions` finalizes globals and functions for the GCC middle end.

Several internal control-flow patterns matter:
- Zero-sized type handling is pervasive. `Bvariable::get_tree`, `assignment_statement`, `init_statement`, `temporary_variable`, `constructor_expression`, `array_constructor_expression`, and `non_zero_size_type` all special-case zero-sized objects to avoid linker or GIMPLE issues.
- Arithmetic lowering first maps frontend operators to GCC `tree_code`s. Checked arithmetic uses `__builtin_*_overflow` plus `__builtin_abort` rather than manual range logic.
- Floating-point expressions optionally widen to `excess_precision_type`, then convert back.
- `call_expression` may swap builtin math calls to excess-precision variants and preserves static chains for nested functions.
- `block` builds both `BLOCK` and `BIND_EXPR` scaffolding, then `block_add_statements` fills the body later.
- `function_defer_statement` synthesizes a label and try/catch loop to implement deferred-call unwinding behavior.
- `write_global_definitions` preserves trees from GC, ensures functions have `struct function` state, finalizes them through `cgraph_node::finalize_function`, and hands everything to `wrapup_global_declarations`.

## Dependencies
- Deeply coupled to GCC internals: `tree.h`, `stor-layout.h`, `gimplify.h`, `function.h`, `cgraph.h`, `builtins.h`, `output.h`, `varasm.h`, `langhooks.h`, and many more.
- Includes Rust frontend glue: `rust-system.h`, `rust-location.h`, `rust-linemap.h`, `rust-backend.h`, `rust-object-export.h`, `rust-gcc.h`, `backend/rust-tree.h`, `backend/rust-builtins.h`.
- Uses diagnostics through `rust_error_at` for runtime-detected frontend issues like division by zero or invalid shift counts.

## Integration points
- Implements the declarations from `rust-backend.h`.
- Is initialized by `Session::init()` through `Backend::init()`.
- Supports code generation performed later by compilation passes via `Compile::Context`.
- Uses `rust_field_alignment` from `rust-object-export.cc`.
- Supplies symbol declarations and bodies that GCC middle-end optimization and final code generation consume.

## Risks
- This code is extremely sensitive to GCC `tree` invariants; many helpers call `gcc_assert` or `rust_unreachable` rather than recovering.
- Zero-sized-type workarounds are scattered across many helpers, so omissions can lead to linker failures or invalid GIMPLE.
- `negation_expression` appears to convert back from `expr_tree` rather than `new_tree` after excess-precision handling, which is a suspicious implementation detail worth manual review.
- `Backend::init` currently contains many commented-out builtin definitions, suggesting partial backend capability or deferred implementation.
- Temporary-variable and block wiring manipulate GCC internals directly; incorrect scope attachment would produce hard-to-debug backend failures.

## Test/build signals
- No local selftests appear here.
- Build-time integration is strong because this file defines the concrete backend symbols declared in `rust-backend.h`.
- Runtime diagnostics exist for some semantic hazards such as division by zero and oversized shifts.
