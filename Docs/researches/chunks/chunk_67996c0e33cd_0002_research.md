# Chunk Research: chunk_67996c0e33cd_0002

Source path: `sources/gcc/gcc/expr.cc`
Line range: 8336-14894

## Scope

This chunk covers the central RTL expansion machinery in `expr.cc`. It begins inside `store_field`, after the function has already decided to use bit-field-style storage for an expression, and then includes reference decomposition, operand forcing, safety analysis, address expansion, constructor expansion, most of `expand_expr_real_2`, all visible dispatch logic in `expand_expr_real_1`, comparison/store-flag helpers, switch jump-table helpers, vector constant conversion, exception personality helpers, expression-size helpers, and table-based CRC expansion helpers.

The range is not self-contained at either boundary. The `store_field` signature and first decision predicates start before line 8336, and later code after line 14894 may continue with additional CRC or expression helper routines.

## APIs And Entry Points

Visible public or externally used APIs include:

- `get_inner_reference` decomposes nested `COMPONENT_REF`, `BIT_FIELD_REF`, `ARRAY_REF`, `ARRAY_RANGE_REF`, complex-part refs, `VIEW_CONVERT_EXPR`, and selected `MEM_REF` forms into a base object, bit size, bit position, byte offset tree, access mode, signedness, storage order, and volatility.
- `force_operand` lowers arithmetic or unary RTL expressions into registers, memory, or constants by recursively expanding operands and emitting arithmetic, conversion, division, multiplication, and shift instructions.
- `safe_from_p` conservatively checks whether expanding a tree expression can reference an RTL object that is being modified.
- `highest_pow2_factor`, `convert_tree_comp_to_rtx`, and `expand_operands` provide small shared helpers for alignment, comparison-code translation, and safe two-operand expansion.
- `expand_expr_real`, `expand_expr_real_gassign`, `expand_expr_real_1`, and `expand_expr_real_2` form the main tree-to-RTL expression expansion dispatcher.
- `string_constant` and `byte_representation` expose `constant_byte_string`, which recognizes string constants and constant byte representations behind address, pointer-plus, SSA, declaration, constructor, and string forms.
- `maybe_optimize_mod_cmp`, `maybe_optimize_pow2p_mod_cmp`, and `maybe_optimize_sub_cmp_0` rewrite comparison operands during RTL expansion when cost or undefined-overflow rules make a cheaper compare available.
- `try_casesi` and `try_tablejump` attempt target-specific switch lowering through `casesi` or tablejump instructions.
- `build_personality_function` and `get_personality_function` create and retrieve exception personality function RTL.
- `expr_size` and `int_expr_size` compute expression object size in RTL or host integer form.
- CRC-related APIs in this chunk include `gf2n_poly_long_div_quotient`, `expand_crc_table_based`, `generate_reflecting_code_standard`, `gen_common_operation_to_reflect`, `reflect_{8,16,32,64}_bit_value`, and `expand_reversed_crc_table_based`.

Important static helpers visible here include `target_align`, `highest_pow2_factor_for_target`, `expand_expr_constant`, `expand_expr_addr_expr_1`, `expand_expr_addr_expr`, `expand_constructor`, `expand_cond_expr_using_cmove`, `expand_misaligned_mem_ref`, `expand_expr_divmod`, `expr_has_boolean_range`, `stmt_is_replaceable_p`, `reduce_to_bit_field_precision`, `is_aligning_offset`, `constant_byte_string`, `expand_single_bit_test`, `do_store_flag`, `do_tablejump`, `const_vector_mask_from_tree`, `const_vector_from_tree`, `tree_expr_size`, and CRC table assembly/calculation helpers.

## Control Flow

The chunk starts in the bit-field branch of `store_field`. The visible logic expands the RHS, normalizes multi-location call results (`PARALLEL`) through `emit_group_store`, handles BLKmode call results in registers, adjusts aggregate integer-mode values for reverse storage order and big-endian placement, performs block moves when both sides are BLKmode memory, extracts small BLKmode values into integer modes when needed, and finally calls `store_bit_field`. The alternate visible tail handles byte-aligned ordinary field storage through `adjust_address`, constructor storage, and `store_expr`.

`get_inner_reference` first derives the access mode, size, signedness, and reverse-storage flag from the outermost reference. It then walks inward through nested refs, accumulating a constant/poly bit offset plus a byte offset tree. It treats `MEM_REF` of `MEM[&decl, off]` specially by returning the underlying decl, marks volatile references, splits constant and variable offsets, and chooses BLKmode for byte-aligned BLKmode bit-fields.

Address expansion flows through `expand_expr_addr_expr` into `expand_expr_addr_expr_1`. Constants and `CONST_DECL`s are placed in constant storage, `INDIRECT_REF` and `MEM_REF` are reduced to pointer expressions, `TARGET_MEM_REF` uses `addr_for_mem_ref`, and decls/constructors are expanded to memory before extracting their address. For nested components, it calls `get_inner_reference`, recursively expands the base address, adds variable offsets and byte bit positions, and handles address-space-specific pointer/address modes.

`expand_constructor` chooses between zeroing a BLKmode target, using a constant definition in memory, returning `NULL_RTX` when callers want to avoid a temporary, allocating a temporary when the target is unsafe or volatile, and finally calling `store_constructor`.

`expand_expr_real` is a thin error-mark guard and delegates to `expand_expr_real_1`. `expand_expr_real_gassign` converts a GIMPLE assignment into `separate_ops` and either tries conditional-compare expansion, calls `expand_expr_real_2`, or expands a single RHS directly.

`expand_expr_real_2` handles simple unary, binary, and ternary expressions. It includes conversion handling, union conversions, address-space conversions, pointer plus/minus, multiply/divide/modulo, widening multiply/sum/vector patterns, fixed/floating conversions, negation/absolute/min/max, bitwise and shift operations, comparisons, complex construction, vector duplicate/series/pack/permute operations, conditional expressions, and bit insertions. Many cases choose between target patterns and fallback sequences, with cost comparisons for positive signed-vs-unsigned division, positive extension, `X / Y * Y` vs `X - X % Y`, and modulo-compare rewrites.

`expand_expr_real_1` handles broad tree-code dispatch: labels, SSA names, declarations, constants, constructors, target/memory references, array/component/bit-field/range references, calls, view conversions, assignments used for side effects, address expressions, complex-part reads, and lowered/unreachable tree forms. It delegates ordinary simple operations back to `expand_expr_real_2`.

Reference expansion under `normal_inner_ref` is a major control-flow cluster. It calls `get_inner_reference`, expands the base with `inner_reference_p`, forces to memory when offsets, BLKmode, out-of-object accesses, constants, or non-memory values require it, handles `CONCAT` complex results, applies variable offsets, preserves volatility and function-decl alignment, decides whether to use `extract_bit_field` or an adjusted memory reference, handles reverse storage order, zero-sized fields, BLKmode block moves, and final mode conversion.

Comparison expansion flows through `do_store_flag`. It rejects BLKmode and function-pointer canonicalization cases, handles vector comparisons, applies modulo and signed-overflow comparison rewrites, normalizes comparisons against `0`, `1`, and `-1`, turns single-bit equality tests into extraction/xor sequences when profitable, expands operands, masks boolean-vector padding, and calls `emit_store_flag_force`.

Switch lowering first tries `try_casesi` when the target has `casesi`, converting/truncating the index safely and emitting the target jump insn. `try_tablejump` subtracts the minimum value, expands the index, and calls `do_tablejump`, which range-checks, converts to `Pmode`, constructs the case-vector address, loads the table entry, and emits `targetm.gen_tablejump`.

CRC helpers generate either forward or reversed table-based CRC sequences. They build constant lookup tables with `output_constant_def`, compute table indexes from CRC/data bytes, load table entries, shift the running CRC, xor the table value, and move the final value to the destination.

## State And Data

The state manipulated here is mostly transient RTL expansion state:

- `target`, `subtarget`, `original_target`, and `alt_rtl` carry preferred result locations and fallback pre-legitimization memory references.
- `modifier` controls whether expansion may return sums, constant addresses, initializer forms, stack-parameter-safe code, memory references, or write destinations.
- `inner_reference_p` suppresses automatic realignment of inner memory references so callers can preserve exact object-layout semantics.
- `reduce_bit_field` and the local `EXTEND_BITINT` macro enforce reduced precision for partial integer and `_BitInt` values when mode precision exceeds type precision.
- `bitint_extended` is consulted through target `_BitInt` ABI information so loads from memory, parameters, and returns can be extended correctly.
- Memory RTL attributes such as alias sets, `MEM_VOLATILE_P`, `MEM_ALIGN`, `MEM_ADDR_SPACE`, and `MEM_EXPR` are copied, adjusted, or deliberately cleared when temporary memory is introduced.
- Global expansion state is observed through `currently_expanding_to_rtl`, `currently_expanding_gimple_stmt`, `crtl`, `cfun`, `dump_file`, `dump_flags`, optimization flags, target hooks, and target instruction availability.
- CRC table helpers create constant table objects in static storage and return RTL addresses to those tables.

Key invariants visible in this range:

- Bit positions used for extraction and storage are asserted or normalized to be non-negative before bit-field operations.
- Variable-sized BLKmode bit-fields are rejected in the visible `store_field` branch.
- BLKmode block moves require byte-aligned bit positions and memory operands.
- Many expansion paths avoid using a supplied target if it is unsafe, volatile, a hard register across branches, mode-incompatible, or a stack parameter target that could be clobbered by intermediate libcalls.
- `get_inner_reference` may return `BLKmode` and `bitsize == -1` for variable-sized objects whose address can be found but whose direct access cannot be represented.
- Store-flag expansion commits to expanded operands only when it expects a set-flag style lowering to be viable.

## Dependencies

This chunk depends on GCC tree, GIMPLE, RTL, and target backend infrastructure:

- Tree forms and helpers: `TREE_CODE`, `TREE_TYPE`, `TYPE_MODE`, `TYPE_SIZE`, `DECL_RTL`, `DECL_MODE`, `DECL_SIZE`, `DECL_FIELD_BIT_OFFSET`, `component_ref_field_offset`, `array_ref_low_bound`, `array_ref_element_size`, `handled_component_p`, `ctor_for_folding`, `fold_ctor_reference`, and storage-order predicates.
- RTL constructors and predicates: `rtx`, `MEM_P`, `REG_P`, `SUBREG`, `CONCAT`, `PARALLEL`, `gen_reg_rtx`, `gen_rtx_MEM`, `adjust_address`, `offset_address`, `validize_mem`, `copy_rtx`, `emit_move_insn`, `emit_insn`, `emit_label`, `emit_jump_insn`, and `start_sequence`/`end_sequence`.
- Expansion and optab helpers: `expand_expr`, `expand_normal`, `store_expr`, `store_constructor`, `store_bit_field`, `extract_bit_field`, `expand_binop`, `expand_unop`, `expand_mult`, `expand_divmod`, `expand_shift`, `expand_variable_shift`, `expand_widen_pattern_expr`, `emit_conditional_move`, `emit_store_flag_force`, `expand_builtin`, `expand_call`, and `expand_internal_call`.
- Alias, dependence, and alignment support: `alias_sets_conflict_p`, `get_alias_set`, `true_dependence`, `get_object_alignment`, `memory_address_addr_space_p`, `target_align`, `mark_reg_pointer`, and `targetm.slow_unaligned_access`.
- GIMPLE/SSA helpers: `get_gimple_for_ssa_name`, `get_def_for_expr`, `get_def_for_expr_class`, `ssa_is_replaceable_p`, `SSA_NAME_DEF_STMT`, immediate-use iteration, and range queries such as `get_range_pos_neg` and `ssa_name_has_boolean_range`.
- Target hooks and machine descriptions: address-space conversion hooks, conditional move support, ccmp support, `casesi`/tablejump hooks, builtin expansion hooks, `_BitInt` ABI hooks, exception unwind personality selection, and optab handlers including `movmisalign_optab`.
- Constant and string support: `output_constant_def`, `tree_output_constant_def`, `native_encode_initializer`, `native_encode_expr`, `build_string_literal`, `const_vector_from_tree`, and wide-int/poly-int utilities.

## Risks And Edge Cases

- The chunk is highly target-sensitive. Small changes to alignment, address-space conversion, `movmisalign` handling, or target availability checks can cause backend ICEs or wrong code only on strict-alignment, non-generic address-space, vector, or unusual ABI targets.
- `get_inner_reference` is shared by address expansion, load expansion, and store expansion. Incorrect offset splitting or volatile propagation can affect aliasing, memory ordering, and object-layout correctness across many front ends.
- Reverse storage order handling is subtle. Several paths flip aggregate integer-mode values before or after bit-field extraction/storage; changing the order can silently reverse bits/bytes for scalar-storage-order types.
- Target reuse is guarded by `safe_from_p`. Overly optimistic results can clobber operands during expansion, while overly pessimistic results increase temporaries and may change ABI-sensitive stack-parameter behavior.
- `_BitInt` extension logic depends on target ABI state and on distinguishing SSA temporaries from values exposed across ABI boundaries. Missing an extension can leave padding bits undefined; adding one in the wrong place can change value semantics or cost.
- Cost-based alternatives emit one of multiple already-built RTL sequences. Any path that expands operands with side effects before choosing a sequence risks duplicate or lost side effects; this code carefully sequences expansion and uses already expanded operands in several optimizations.
- BLKmode and zero-sized object handling is full of special cases for Ada, constructors, unchecked conversions, and aggregate fields. Simplifying these paths can break languages or extensions that rely on unusual but valid layout behavior.
- `constant_byte_string` builds string views from constructors and native encodings. It assumes sane 8-bit host/target bytes for value representations and must avoid pointer-to-array cases that would produce misleading byte strings.
- Modulo comparison rewrites rely on exact type precision, signedness, divisor constraints, and absence of nearby div/mod uses that should be combined. Incorrect application could change signed modulo semantics or lose a target-preferred div/mod pair.
- CRC table generation uses static constant data emitted during expansion. Polynomial width, reflection, table element mode, and address arithmetic must stay consistent or generated CRC builtins will compute wrong results.

## Unresolved Cross-Chunk References

- The beginning of `store_field`, including its signature, top-level predicate that enters the visible bit-field branch, and earlier store cases, is before line 8336.
- Forward declarations and shared helper definitions for functions used here, including `get_subtarget`, `store_field`, `reduce_to_bit_field_precision`, `do_store_flag`, and `const_vector_from_tree`, are outside this chunk.
- The full definitions of many callees are outside this range, including block-move support, assignment expansion, builtin expansion, internal-call expansion, vector permutation/widening helpers, comparison/jump helpers, and target optab machinery.
- `expand_expr_real_1` depends on tree codes being lowered by gimplification, EH lowering, and CFG expansion; the producers and validators for those invariants are outside this chunk.
- The global `_BitInt` state (`bitint_extended`) and its initialization context are only partially visible here.
- CRC helper usage sites and any helper routines after `expand_reversed_crc_table_based` are outside the requested range, so this chunk cannot determine every caller or later CRC variant.
- Exception personality declarations depend on language hooks and target unwind policy configured elsewhere.
