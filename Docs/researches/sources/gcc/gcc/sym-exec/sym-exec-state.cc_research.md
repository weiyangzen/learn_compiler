# Research: sources/gcc/gcc/sym-exec/sym-exec-state.cc

## Purpose
`sym-exec-state.cc` implements GCC's bit-level symbolic path state. It turns tree-level operations and branch predicates into bit-vector transformations and symbolic boolean expression trees so the symbolic executor can reason about values of SSA names, conditions, and CRC-style linear feedback computations.

## Important APIs/data structures
- `state::var_states`: maps each tracked GCC `tree` to a `value` object containing owned `value_bit *` elements.
- `state::conditions`: set of accumulated `bit_expression *` path constraints.
- `state::do_operation`: top-level dispatcher from `tree_code` to assignment, bitwise ops, shifts, add/sub/mul, and unary complement.
- `state::do_binary_operation`: shared preprocessing for binary ops; it declares missing symbolic operands, materializes constant operands, checks sizes, runs the selected operation, and emits dump output.
- Bitwise/arithmetic primitives: `do_and`, `do_or`, `do_xor`, `do_shift_left`, `do_shift_right`, `do_add`, `do_sub`, `do_mul`, `full_adder`, `additive_inverse`, `shift_left_by_const`, `shift_right_by_const`.
- Predicate handling: `add_equal_cond`, `add_not_equal_cond`, `add_greater_than_cond`, `add_less_than_cond`, `add_greater_or_equal_cond`, `add_less_or_equal_cond`, `add_bool_cond`, plus builders `construct_equal_cond`, `construct_great_than_cond`, and `construct_less_than_cond`.
- CRC/LFSR helpers: `create_reversed_lfsr`, `create_forward_lfsr`, and `create_lfsr`.

## Control flow
- Construction/copy/destruction first establish ownership rules. The copy constructor deep-copies every tracked bit and condition; the destructor releases conditions and relies on `value` destructors for bit cleanup.
- Most execution requests flow through `do_operation`. It switches on `tree_code`, then calls `do_binary_operation` or a specialized unary path.
- `do_binary_operation` is the common staging point: it ensures destination and operands exist, creates constant `value` temporaries for `INTEGER_CST`, checks size compatibility, runs the chosen member-function operator, and prints the resulting symbolic value.
- Bitwise ops share `operate`, which iterates bit positions and applies function pointers such as `and_two_bits`, `or_two_bits`, `xor_two_bits`, `shift_left_sym_bits`, or `full_adder`.
- Shifts split on whether the shift amount is constant. Constant shifts produce concrete bit relocation with sign or zero fill; symbolic shifts build expression nodes instead.
- Arithmetic uses ripple-carry style symbolic execution. `do_add` chains `full_adder`; `do_sub` computes two's-complement inverse then reuses add; `do_mul` accumulates shifted partial products and partially handles symbolic multiplier bits.
- Condition handling flows through `add_binary_cond`: validate at least one declared operand, declare the peer operand if needed, materialize constants, call the specific comparator, then print the updated condition set.
- Comparator implementations first attempt constant folding and obvious contradictions, then build symbolic `bit_condition`, `bit_or_expression`, and `bit_and_expression` trees that encode lexicographic bit comparison semantics.
- Origin-complement helpers walk existing expression trees, toggling only symbolic bits that came from a particular source `tree`. This supports path negation without rebuilding the entire state from scratch.
- `create_lfsr` validates CRC/polynomial width assumptions, materializes a symbolic CRC input, and derives a forward or reversed LFSR bit-vector using the lower-level helpers.

## Dependencies
- Uses symbolic-expression node classes from the symbolic executor support headers, including `bit`, `symbolic_bit`, `bit_expression`, `bit_condition`, `bit_or_expression`, `bit_and_expression`, `bit_complement_expression`, and shift-expression nodes.
- Depends on GCC IR utilities and globals such as `tree`, `TREE_TYPE`, `TYPE_SIZE`, `TREE_CODE`, `tree_to_uhwi`, `tree_to_shwi`, `get_tree_code_name`, `dump_file`, and `dump_flags`.
- Uses GCC containers `vec`, `hash_map`, and `hash_set`.

## Integration points
- This file is the execution engine behind any pass that wants to symbolically evaluate GCC tree expressions one bit at a time.
- `tree` operands let it integrate directly with SSA names, decls, and constants produced elsewhere in the middle end.
- Dump printing hooks into GCC's pass-dump infrastructure, making symbolic states and conditions observable in compiler diagnostics.
- The LFSR entry points give CRC-analysis code a reusable symbolic model instead of duplicating feedback-register logic.

## Risks
- Memory management is explicit and nontrivial. Many paths copy, replace, and delete raw expression nodes; a missed delete or aliased pointer would be hard to detect.
- `do_mul` only accumulates constant-1 and symbolic multiplier bits; zeros are skipped implicitly, and more exotic expression simplification is limited. Precision or performance issues can appear quickly on wide symbolic values.
- Comparison builders mutate `last_cond_status` while also possibly returning partial expressions. Callers must interpret both the return value and status correctly.
- The code uses `MAX_VALUE_SIZE` temporaries in condition preprocessing even when operand widths come from tracked values, so future wider analysis may need audit.
- Dump-driven debugging suggests behavior is validated by integration tests rather than narrow unit tests, which raises regression risk for subtle expression-sharing changes.

## Test/build signals
- Frequent `dump_file` / `TDF_DETAILS` logging shows the intended validation path: compiler dumps should expose declaration, execution, value, and condition updates.
- Unsupported operations are explicitly reported through dump warnings rather than hard failures, implying tests must verify graceful degradation as well as successful modeling.
- CRC/LFSR validation includes early rejection messages for malformed polynomials, which are useful observable signals in pass-specific tests.
