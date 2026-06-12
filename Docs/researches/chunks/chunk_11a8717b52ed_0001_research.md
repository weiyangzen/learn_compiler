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
