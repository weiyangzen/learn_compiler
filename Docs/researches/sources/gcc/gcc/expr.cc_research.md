# Research: sources/gcc/gcc/expr.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_11a8717b52ed_0001: lines 1-8335
- chunk_67996c0e33cd_0002: lines 8336-14894

## Synthesized Findings

### chunk_11a8717b52ed_0001 lines 1-8335

# Chunk Research: chunk_11a8717b52ed_0001

Source: `sources/gcc/gcc/expr.cc`, lines 1-8335

## Scope

This chunk covers the opening half of GCC's tree-to-RTL expression expander implementation. The covered code initializes expression expansion state, performs scalar mode conversions, implements piecewise memory operations, expands block move/compare/clear operations, handles aggregate values split across registers, emits scalar and complex moves, pushes call arguments, expands assignments, stores expressions into RTL targets, categorizes constructors, and begins `store_field`.

The chunk ends in the middle of `store_field`, so all behavior after the first bitfield-store setup path is a cross-chunk dependency.

## APIs and Entry Points

Global state and initialization:

- `int cse_not_expected`: expansion-time tuning flag affecting willingness to emit volatile wrappers and indirect addresses.
- `int bitint_extended`: cached target `_BitInt` extension behavior for expansion.
- `init_expr_target()`: probes target move recognizers to fill `direct_load`, `direct_store`, and `float_extend_from_mem`.
- `init_expr()`: clears `crtl->expr` at function start.

Mode conversion:

- `convert_move(to, from, unsignedp)`: emits conversion from one non-BLK RTL mode to another.
- `convert_modes(mode, oldmode, x, unsignedp)` / `convert_to_mode`: returns an RTL value converted to a mode, using lowparts where valid or emitting a temp conversion.
- `convert_float_to_wider_int` and `convert_wider_int_to_float`: ABI-oriented reinterpret-and-convert helpers.

Piecewise and block memory APIs:

- `can_move_by_pieces`, `by_pieces_ninsns`, `move_by_pieces`, `store_by_pieces`, `clear_by_pieces`, and `can_store_by_pieces`.
- `emit_block_move_hints` / `emit_block_move`: top-level block copy/move expansion.
- `emit_block_op_via_libcall`: expands `memcpy`, `memmove`, or `memcmp` calls through normal call expansion.
- `expand_cmpstrn_or_cmpmem`, `emit_block_cmp_hints`, `emit_block_cmp_via_loop`: block comparison paths.
- `clear_storage_hints` / `clear_storage`, `set_storage_via_libcall`, `set_storage_via_setmem`: zero/set memory expansion.

Aggregate and group register handling:

- `move_block_to_reg`, `move_block_from_reg`.
- `gen_group_rtx`, `emit_group_load`, `emit_group_load_into_temps`, `emit_group_move`, `emit_group_move_into_temps`, `emit_group_store`, `maybe_emit_group_store`.
- `copy_blkmode_from_reg`, `copy_blkmode_to_reg`: BLKmode aggregate transfers to/from scalar registers.
- `use_reg_mode`, `clobber_reg_mode`, `use_regs`, `use_group_regs`.

Move and push emission:

- `write_complex_part`, `read_complex_part`.
- `emit_move_insn`, `emit_move_insn_1`, `gen_move_insn`.
- `push_block`, `find_args_size_adjust`, `fixup_args_size_notes`, and, under `PUSH_ROUNDING`, `emit_single_push_insn`.
- `emit_push_insn`: main call-argument stack/register push path.

Assignment and storage:

- `expand_assignment`: tree assignment lowering to RTL stores.
- `emit_storent_insn`: non-temporal store optab wrapper.
- `store_expr`: computes a tree expression and stores it into an RTL target.
- `get_bit_range`, `non_mem_decl_p`, `mem_ref_refers_to_non_mem_p`, and `optimize_bitfield_assignment_op`: assignment helpers for bitfields, non-memory declarations, reverse storage order, and compound bitfield updates.

Constructor storage:

- `count_type_elements`, `categorize_ctor_elements`, `immediate_const_ctor_p`, `complete_ctor_at_level_p`, `mostly_zeros_p`, `all_zeros_p`.
- `store_constructor_field`, `store_constructor`.
- `store_field` starts at the end of the chunk and is incomplete here.

## Control Flow

Initialization flow:

`init_expr_target` fabricates representative `MEM` and `REG` RTL and runs `recog` over load and store patterns for every machine mode. The results populate `direct_load` and `direct_store`, which later decide whether a memory object can be accessed by changing modes directly or must go through bitfield/move fallback code. It also probes floating-point extension-from-memory support by walking scalar float modes and `can_extend_p`.

Scalar conversion flow:

`convert_move` first strips suitable promoted `SUBREG`s, handles equal-mode moves and vector conversions, then delegates scalar conversions to `convert_mode_scalar`. `convert_mode_scalar` splits into floating, partial integer, fixed-point, multiword integer, word-or-smaller integer, and fallback paths. Floating conversions prefer direct optabs, then special BF/HF/SF inline sequences, then libcalls. Integer conversions prefer direct extend/truncate optabs, use full-word or intermediate modes where possible, and manually fill multiword extensions when no direct instruction exists. `convert_modes` is the non-mutating wrapper that returns lowparts for cheap truncations or creates a new temp register and calls `convert_move`.

By-pieces flow:

The abstract driver `op_by_pieces_d::run` chooses the widest supported scalar integer or QI vector mode, emits repeated operations through virtual `generate`, then steps down to narrower modes for tails. It can reverse direction for decrementing addresses and can intentionally overlap final operations when `targetm.overlap_op_by_pieces_p()` allows it. Derived classes specialize generation for moves, constant stores/clears, and equality comparisons. `pieces_addr` owns address decisions, including existing autoinc RTL, synthetic pre-decrement/post-increment setup, and constant-source callbacks.

Block move flow:

`emit_block_move_hints` is the main decision tree:

- Return immediately on zero size or identical non-volatile source/destination.
- Normalize operands to BLKmode and annotate `MEM_SIZE` for constant sizes.
- Prefer target `cpymem`/`movmem` patterns when scalar pieces are not available or overlap matters.
- Use `move_by_pieces` for constant-size non-overlap copies when the target hook approves.
- Use a libcall when allowed and address spaces are generic.
- Use inline loops when libcalls are disabled or `flag_inline_stringops` requests inlining.
- For possible overlap, either target `movmem`, an oriented forward/backward loop, or report failure through `is_move_done`.

Block compare flow:

`emit_block_cmp_hints` handles zero-length equality, then uses compare-by-pieces for constant-length equality-only comparisons if profitable. Otherwise it tries `cmpmem` optab expansion and, when stringops inlining is enabled, falls back to `emit_block_cmp_via_loop`. The loop compares `incr`-sized units, branches on differences, and either returns boolean nonzero for equality-only queries or recursively narrows to word/byte granularity to produce memcmp-style signed results.

Move emission flow:

`emit_move_insn` validates constants and memory addresses, tries to avoid expensive mode-change round trips through memory for same-size `SUBREG` moves, optionally compresses exact floating constants into narrower constants plus extension, then calls `emit_move_insn_1`. The low-level function tries a mode move optab first, then complex part moves, integer-mode moves for decimal/fixed/CC/other same-size modes, and finally multiword word-by-word moves.

Push flow:

`emit_push_insn` handles BLKmode or under-aligned values as block copies to argument stack slots, scalar partial-in-register arguments as word pushes, and ordinary scalar pushes as either push patterns or stores into preallocated argument memory. It also loads partial register arguments after stack stores and contains sibling-call overlap checks that may return false when safe copying cannot be proven.

Assignment and store flow:

`expand_assignment` first skips erroneous and no-op assignments. Misaligned non-BLK memory stores use `movmisalign` if available or `store_bit_field`. Component, array, reverse-storage, and non-memory references go through `get_inner_reference`, compute bit positions/ranges, adjust offsets, and store via `store_field`, `store_expr`, or special CONCAT/complex handling. Ordinary assignments expand the destination and then call `store_expr`, with special handling for calls, return registers, BLKmode returns in registers, group register returns, and structure-return overlap.

`store_expr` handles void expressions, compound expressions, BLKmode conditionals, promoted subreg targets, string constants, normal expression expansion, and final copy-back. It chooses between mode conversion, bitfield store, string copy plus clear, group load/store, BLK block move, non-temporal store, reverse storage flipping, and ordinary `emit_move_insn`.

Constructor flow:

Constructor analysis counts nonzero, unique nonzero, initialized, sparse, and padding-sensitive fields. `store_constructor` uses this to decide whether to clear the destination first, clobber dead register contents, or emit direct element stores. Records/unions iterate fields, arrays handle constant and range indexes including generated loops for large dynamic ranges, RAW_DATA_CST uses by-pieces where possible, and vectors use `vec_duplicate`, bitmask sign-extension, `vec_init`, or element stores.

## State and Data Invariants

- `direct_load` and `direct_store` are initialized by target pattern recognition and later trusted by conversion and field-store code.
- `float_extend_from_mem` records whether a target can extend a narrower constant spilled to memory, used by `compress_float_constant`.
- `crtl->expr` is function-local expansion state and is reset by `init_expr`.
- `stack_pointer_delta` and `REG_ARGS_SIZE` notes are maintained around pushes by `emit_single_push_insn` and `fixup_args_size_notes`.
- Temporary slot lifetimes are bracketed with `push_temp_slots`, `preserve_temp_slots`, and `pop_temp_slots` in assignment/store paths.
- `MEM_ALIGN`, `MEM_ALIAS_SET`, `MEM_EXPR`, `MEM_VOLATILE_P`, `MEM_KEEP_ALIAS_SET_P`, and `MEM_SIZE` are actively rewritten to preserve aliasing, volatility, object-size, and bitfield semantics.
- `SUBREG_PROMOTED_VAR_P`, promoted sign, and promoted/unpromoted modes are central to avoiding invalid stores into promoted pseudos.
- `TYPE_REVERSE_STORAGE_ORDER` and `REF_REVERSE_STORAGE_ORDER` can force byte-order flipping before stores.
- `ctor_completeness` tracks sparse constructors and padding-sensitive union/non-union cases.

## Dependencies

Target hooks and machine description dependencies:

- `targetm.hard_regno_mode_ok`, `targetm.slow_unaligned_access`, `targetm.use_by_pieces_infrastructure_p`, `targetm.overlap_op_by_pieces_p`, `targetm.compare_by_pieces_branch_ratio`.
- `targetm.calls.*` hooks for push behavior, argument passing, padding, partial bytes, return-in-msb, and cumulative argument advancement.
- `targetm.gen_load_multiple`, `targetm.gen_store_multiple`, `targetm.have_load_multiple`, `targetm.have_store_multiple`.
- Optabs and patterns: `mov_optab`, `zext_optab`, `sext_optab`, `trunc_optab`, `vec_duplicate_optab`, `vec_init_optab`, `cpymem_optab`, `movmem_optab`, `cmpmem_optab`, `setmem_optab`, `storent_optab`, `push_optab`, arithmetic optabs, and conditional compare support.

RTL and expander dependencies:

- RTL constructors and emitters from `rtl.h`, `emit-rtl.h`, `recog.h`, `explow.h`, `expmed.h`, `optabs.h`.
- `store_bit_field`, `extract_bit_field`, `expand_binop`, `expand_shift`, `expand_call`, `expand_expr`, `expand_expr_real`, `expand_normal`, `jumpif`, `jumpifnot`.
- Stack helpers such as `anti_adjust_stack`, `do_pending_stack_adjust`, `NO_DEFER_POP`, `OK_DEFER_POP`.

Tree/GIMPLE dependencies:

- Tree layout and type queries from `tree.h`, `stor-layout.h`, `fold-const.h`, `tree-dfa.h`, `gimple.h`.
- SSA/GIMPLE lookup through `get_gimple_for_ssa_name`, `gimple_assign_rhs_code`, and assignment RHS accessors.
- Constructor, initializer, and static constant helpers such as `initializer_zerop`, `initializer_constant_valid_p`, `tree_output_constant_def`, `uniform_vector_p`.

Runtime/builtin dependencies:

- Builtin declarations and expansion for `memcpy`, `memmove`, `memcmp`, and `memset`.
- Normal call expansion is intentionally used instead of libcall conventions because these builtins can be user-provided.

## Risks and Edge Cases

- The block move decision tree is sensitive to overlap. If `might_overlap` is true and no safe target pattern or oriented loop is selected, scalar by-pieces and memcpy-style libcalls are intentionally avoided.
- Mode conversion must preserve promoted subreg semantics. Incorrect sign or precision handling can break language-level integer promotion invariants.
- Partial integer modes assume target-provided conversion patterns; missing target support trips assertions.
- Floating BFmode/HFmode/SFmode shortcuts depend on NaN and rounding flags. These optimizations are gated but fragile if target formats or flags are wrong.
- Piecewise operations rely on target cost and legality hooks. Bad hook answers can create inefficient or illegal memory accesses.
- `emit_block_move_via_loop` requires `incr` to divide the size/alignment assumptions. The caller computes this via trailing-zero information and by-pieces legality.
- Group register handling assumes target-provided PARALLEL layouts have correct offsets, modes, and null-slot conventions for mixed stack/register parameters.
- Stack push handling is particularly ABI-sensitive: padding direction, `PUSH_ROUNDING`, preallocated argument blocks, sibling calls, and partial register overlap all interact.
- Assignment to bitfields must respect the C++ memory model by limiting accesses to the bitfield representative range. Incorrect `bitregion_start/end` can introduce data races or clobber adjacent bitfields.
- Non-memory declarations and MEM_REFs of register-backed objects must use bitfield/register techniques rather than ordinary addressing.
- Reverse storage order requires explicit value flipping; missing a flip can silently store byte-reversed values.
- Constructor clearing heuristics trade code size and correctness around padding bits. `flag_zero_init_padding_bits` and union padding affect whether a constructor is considered complete.
- RAW_DATA_CST and STRING_CST fast paths depend on length, array type size, and by-pieces constant materialization.
- The chunk stops while `store_field` is still deciding whether to use bitfield operations, so risks in the actual final store mechanics continue into the next chunk.

## Unresolved Cross-Chunk References

- `store_field` continues beyond line 8335. The rest of its bitfield path, direct MEM/component path, return value behavior, and any calls to `store_expr`, `store_bit_field`, or aggregate copy logic must be researched in the next chunk.
- `get_inner_reference`, `safe_from_p`, `highest_pow2_factor`, `highest_pow2_factor_for_target`, `expand_expr_real`, `expand_expr_real_1`, `expand_expr_real_2`, `expand_constructor`, `reduce_to_bit_field_precision`, `do_store_flag`, tablejump helpers, vector constant builders, and `tree_expr_size` are declared or called here but implemented later in `expr.cc`.
- `try_store_by_multiple_pieces` is called by `clear_storage_hints` but is not defined in this chunk.
- `emit_block_copy_via_libcall` and `emit_block_move_via_libcall` are used here but are provided outside this visible range or through included headers/other compilation units.
- Exact behavior of `store_bit_field`, `extract_bit_field`, `flip_storage_order`, `expand_expr_real`, `expand_call`, and alias/TBAA checks comes from other files and later chunks.
- Target hook correctness is assumed throughout; target-specific implementations are outside this chunk.


### chunk_67996c0e33cd_0002 lines 8336-14894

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

