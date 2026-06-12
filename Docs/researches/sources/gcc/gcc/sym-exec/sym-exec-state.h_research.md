# Research: sources/gcc/gcc/sym-exec/sym-exec-state.h

## Purpose
`sym-exec-state.h` declares the bit-level symbolic execution state used by GCC's symbolic executor. It defines the owning container for per-variable symbolic values, the condition set accumulated along a path, and the operation surface that higher-level symbolic execution code can use to model assignments, arithmetic, comparisons, and CRC/LFSR transforms.

## Important APIs/data structures
- `value`: a bit-vector wrapper over `vec<value_bit *>` with ownership semantics, copy support, indexed access, and width/sign metadata through `is_unsigned`.
- `state`: the main path-state object holding `hash_map<tree, value> var_states`, `hash_set<bit_expression *> conditions`, and `condition_status last_cond_status`.
- Internal dispatch typedefs: `binary_func`, `bit_func`, `bit_func3`, and `binary_cond_func` let the implementation map tree operations to bit-level handlers.
- Public mutation/query APIs include `decl_var`, `make_symbolic`, `add_var_state`, `get_value`, `get_conditions`, `do_operation`, `do_assign`, `do_assign_pow2`, the relational condition adders, `add_bool_cond`, and `create_lfsr`.
- Utility surfaces for consumers and debugging: `print_value`, `print_conditions`, `make_number`, `is_bit_vector`, `get_last_cond_status`, and origin-based complement helpers.

## Control flow
- The file splits `state` into private helpers and public orchestration methods. Private helpers cover constant materialization, declaration-on-demand, bitwise/arithmetic primitives, comparison expression builders, and shared preprocessing for binary operations and conditions.
- The template `state::operate` is the central execution skeleton for bitwise/arithmetic operations. It walks destination bits, applies a supplied bit operator over aligned argument bits, then sign-extends or zero-extends from the larger input when widths differ.
- Public entry points such as `do_operation` and the condition adders are designed to route tree-level requests into the lower-level helpers after width checks and constant handling.
- CRC/LFSR support is modeled as a dedicated subflow: the header exposes `create_lfsr`, backed by private `create_reversed_lfsr` and `create_forward_lfsr`.

## Dependencies
- Requires symbolic-bit expression types from `sym-exec-expr-is-a-helper.h`; this header depends on classes such as `value_bit`, `bit`, `symbolic_bit`, and `bit_expression`.
- Uses GCC core containers and IR types: `vec`, `hash_map`, `hash_set`, and `tree`.
- Relies on `condition_status` and tree code enums from the wider symbolic execution / GCC IR environment.

## Integration points
- Higher symbolic-execution passes can construct a `state`, declare or symbolize GCC `tree` values, execute tree operations, and inspect the resulting symbolic bit-vectors and accumulated path conditions.
- The `tree`-keyed `var_states` map makes this state object a bridge between GCC SSA/DECL nodes and symbolic bit expressions.
- The origin-complement APIs suggest integration with branch inversion or path negation logic elsewhere in the symbolic executor.
- LFSR helpers indicate direct use by CRC-recognition or bit-pattern analysis code.

## Risks
- Ownership is manual: `value` stores raw `value_bit *`, and `state` stores raw `bit_expression *`, so callers and implementation must preserve the copy/delete conventions exactly.
- Width compatibility is enforced dynamically rather than statically. Incorrect caller assumptions about `tree` sizes can silently degrade analysis or reject operations.
- `MAX_VALUE_SIZE` is fixed at 64 and influences temporary constant materialization in condition handling; wider targets or future extensions need care.
- `state::operate` sign-extends from the shorter operand's last bit, so mistakes around `is_unsigned` or destination width can distort symbolic results.

## Test/build signals
- The header exposes debugging-oriented printers and condition-status reporting, which matches an implementation intended to be inspected through GCC dump files rather than standalone unit tests.
- No standalone test hooks appear in the declarations; validation likely comes from symbolic-execution pass tests and compiler dump comparisons.
- The API is tightly coupled to GCC container/GC conventions and is not freestanding outside the compiler build.
