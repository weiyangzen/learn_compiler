# Research: sources/gcc/gcc/rust/rust-backend.h

## Purpose
Declares the Rust frontend's abstract backend interface as a namespace of GCC-tree-producing functions. It is the main contract used by later frontend stages to construct types, expressions, statements, variables, labels, functions, and global definitions without depending directly on all GCC tree-building details.

## Important APIs/data structures
- `Backend::typed_identifier`: name/type/location triple used for parameters, fields, and results.
- Initialization/debug utilities: `Backend::init`, `debug(tree)`, `debug(Bvariable*)`, `get_identifier_node`.
- Type builders: `wchar_type`, `get_pointer_size`, `raw_str_type`, `integer_type`, `float_type`, `pointer_type`, `reference_type`, `immutable_type`, `function_type`, `function_type_variadic`, `function_ptr_type`, `struct_type`, `union_type`, `array_type`, `named_type`, `type_size`, `type_alignment`, `type_field_alignment`, `type_field_offset`.
- Expression builders: `zero_expression`, `var_expression`, constant constructors, `convert_expression`, field/index accessors, arithmetic/logical/comparison/lazy boolean operations, constructor builders, `array_initializer`, `call_expression`.
- Statement/control-flow builders: `init_statement`, `assignment_statement`, `return_statement`, `if_statement`, `loop_expression`, `exit_expression`, `compound_statement`, `statement_list`, `exception_handler_statement`.
- Scope/variable builders: `block`, `block_add_statements`, `global_variable`, `global_variable_set_init`, `local_variable`, `parameter_variable`, `static_chain_variable`, `temporary_variable`.
- Label/function builders: `label`, `label_definition_statement`, `goto_statement`, `label_address`, `function`, `function_defer_statement`, `function_set_parameters`, `write_global_definitions`, `lookup_field`.
- Helper declarations intentionally left non-static: `fill_in_fields`, `fill_in_array`, `non_zero_size_type`, `convert_tree`.
- Function flag constants: `function_is_declaration`, `function_is_uninlinable`, `function_does_not_return`, `function_in_unique_section`.

## Control flow
This header defines a flat procedural API rather than a class hierarchy. Frontend passes are expected to:
1. Call `Backend::init`.
2. Build types and symbols through the declaration helpers.
3. Build expressions/statements for lowered HIR or later IR.
4. Finalize parameters and global declarations through `function_set_parameters` and `write_global_definitions`.

Comments reveal intended staging: locals are declared before blocks are assembled, temporaries return both a handle and an initialization statement, and global variables may later receive constant initializers or init-function assignments.

## Dependencies
- Pulls in GMP/MPFR/MPC headers, GCC `tree.h`, frontend support headers (`rust-location.h`, `rust-linemap.h`, `rust-diagnostics.h`, `rust-gcc.h`), and utility wrappers such as `util/rust-operators.h`, `util/rust-ggc.h`, and `util/optional.h`.
- Uses `Bvariable` from `rust-gcc.h` as the variable abstraction crossing frontend/backend boundaries.

## Integration points
- Implemented concretely by `rust-gcc.cc`.
- Used by compilation/lowering stages through `Compile::Context` and related frontend code to emit GCC GENERIC trees.
- Tied to diagnostics and location tracking because nearly every builder accepts `location_t`.
- Supports target and ABI-sensitive behavior indirectly through GCC tree primitives and section/function flags.

## Risks
- The interface is broad and mostly unchecked at compile time; invalid tree combinations typically fail deeper in GCC.
- Many helpers rely on the caller already knowing semantic lowering rules, especially around zero-sized types, variadics, static chains, and deferred execution.
- Several comments still reference Go frontend ancestry, which can hide Rust-specific assumptions or stale documentation.

## Test/build signals
- The header itself has no tests, but the API is heavily documented with behavioral expectations that downstream integration depends on.
- Mismatches between declaration and `rust-gcc.cc` implementation would fail compilation/linking immediately.
