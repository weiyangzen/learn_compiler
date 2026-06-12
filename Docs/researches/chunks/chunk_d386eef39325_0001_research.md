# Chunk Research: chunk_d386eef39325_0001

Source: `sources/gcc/gcc/config/i386/i386-expand.cc`  
Line range: 1-9221

## Scope

This chunk contains the beginning of GCC's i386/x86-64 RTL expansion support file. It starts with target-code setup and a broad set of GCC backend includes, then defines expansion helpers used by i386 machine descriptions and target hooks. The covered code lowers moves, vector moves, arithmetic, compares, conditional moves, vector permutations, widening/unpacking, multiword shifts, V1TI/V2DI operations, and the first half of memcpy/memset string-operation expansion.

The chunk ends inside `decide_alg`, so the stringop algorithm selection logic is incomplete in this chunk and must be merged with the next chunk before treating the file-level behavior as complete.

## APIs And Entry Points

Major externally visible or machine-description-facing functions in this chunk:

- `split_double_mode` splits TImode, DImode, P2HImode, and P2QImode operands into low/high halves, preserving repeated volatile MEM references by reusing adjusted addresses.
- `split_double_concat` emits multiword assignment from low/high halves and handles address-register overlap hazards before issuing moves or swap patterns.
- `ix86_expand_clear` emits an x86 zeroing instruction after reload, choosing a flags-clobbering xor-style form unless `TARGET_USE_MOV0` or size preference selects move-zero behavior.
- `ix86_convert_const_wide_int_to_broadcast`, `ix86_broadcast_from_constant`, `ix86_expand_vector_move`, and `ix86_expand_vector_move_misalign` optimize vector constant loads, broadcasts, aligned/unaligned moves, AVX256 splits, and SSE load/store decomposition.
- `ix86_split_mmx_pack`, `ix86_split_mmx_punpck`, `ix86_expand_sse_extend`, and `ix86_expand_sse_unpack` express MMX-sized pack/unpack/extend operations through wider SSE/AVX patterns.
- `ix86_fixup_binary_operands`, `ix86_expand_binary_operator`, `ix86_expand_vector_logical_operator`, `ix86_binary_operator_ok`, `ix86_expand_unary_operator`, and `ix86_unary_operator_ok` normalize operands to match x86 two-address, memory, immediate, and APX NDD constraints.
- `ix86_split_idivmod`, `ix86_emit_binop`, and `ix86_split_lea_for_addr` provide specialized integer lowering for div/mod, flag-clobbering arithmetic, and LEA decomposition into ALU operations.
- Conversion helpers lower unsigned/signed integer-to-FP and vector unsigned-int-to-FP operations using SSE sequences: `ix86_split_convert_uns_si_sse`, `ix86_expand_convert_uns_didf_sse`, `ix86_expand_convert_uns_sidf_sse`, `ix86_expand_convert_sign_didf_sse`, `ix86_expand_convert_uns_sisf_sse`, `ix86_expand_vector_convert_uns_vsivsf`, and `ix86_expand_adjust_ufix_to_sfix_si`.
- FP sign helpers `ix86_expand_fp_absneg_operator`, `ix86_split_fp_absneg_operator`, `ix86_expand_copysign`, and `ix86_expand_xorsign` lower abs/neg/copysign/xorsign through sign-bit masks or integer register manipulation.
- Compare and branch APIs include `ix86_expand_branch`, `ix86_expand_setcc`, `ix86_expand_fp_spaceship`, `ix86_expand_int_spaceship`, `ix86_expand_int_addcc`, `ix86_expand_int_movcc`, `ix86_expand_fp_movcc`, `ix86_expand_mask_vec_cmp`, `ix86_expand_fp_vec_cmp`, `ix86_expand_int_vec_cmp`, `ix86_expand_fp_vcond`, and `ix86_expand_int_vcond`.
- Vector permutation and element reshaping APIs include `ix86_expand_vec_perm_vpermt2`, `ix86_expand_vec_perm`, and `ix86_extract_perm_from_pool_constant`.
- Multiword move and shift APIs include `ix86_split_long_move`, `ix86_split_ashl`, `ix86_split_ashr`, `ix86_split_lshr`, `ix86_split_ashl_ndd`, `ix86_split_rshift_ndd`, `ix86_expand_v1ti_shift`, `ix86_expand_v1ti_rotate`, `ix86_expand_v1ti_ashiftrt`, and `ix86_expand_v2di_ashiftrt`.
- Stringop helpers introduced here include `counter_mode`, `expand_set_or_cpymem_via_loop`, `expand_set_or_cpymem_via_rep`, `emit_memmov`, `emit_memset`, `ix86_expand_aligntest`, `expand_cpymem_epilogue`, `expand_setmem_epilogue_via_loop`, `setmem_epilogue_gen_val`, `expand_setmem_epilogue`, `expand_set_or_cpymem_prologue`, `expand_small_cpymem_or_setmem`, `expand_set_or_cpymem_prologue_epilogue_by_misaligned_moves`, `expand_set_or_cpymem_constant_prologue`, `alg_usable_p`, and the beginning of `decide_alg`.

Important private helpers inside the chunk include `ix86_broadcast`, `ix86_swap_binary_operands_p`, `predict_jump`, `find_nearest_reg_def`, `ix86_unordered_fp_compare`, `ix86_fp_swap_condition`, `ix86_fp_comparison_cost`, `ix86_prepare_fp_compare_args`, `ix86_expand_fp_compare`, `ix86_expand_int_compare`, `ix86_expand_compare`, `ix86_expand_carry_flag_compare`, `ix86_expand_sse_fp_minmax`, `ix86_valid_mask_cmp_mode`, `ix86_use_mask_cmp_p`, `ix86_expand_sse_cmp`, `ix86_emit_vec_binop`, `ix86_prepare_sse_fp_compare_args`, the PCMP immediate mapping helpers, `ix86_expand_int_sse_cmp`, `ix86_split_to_parts`, `ix86_expand_ashl_const`, `ix86_expand_v1ti_to_ti`, `ix86_expand_ti_to_v1ti`, `ix86_replace_reg_with_reg`, `scale_counter`, and `ix86_adjust_counter`.

## Control Flow

The chunk is mostly a library of local expansion routines. Control flow is organized around lowering decisions, target feature gates, and fallback paths:

- Move expansion first canonicalizes operands, legalizes TLS/PIC/GOT/PE-COFF symbolic addresses, forces memory or constants when instruction constraints require it, then emits a raw `SET` or a sequence of auxiliary moves. Vector moves add constant-pool broadcast recognition and unaligned move expansion before falling back to a normal `SET`.
- Binary and unary expansion routines perform two-address operand repair before emission. The `ix86_fixup_binary_operands` family is the central gate that avoids two memory sources, nonmatching memory destinations, constants in source 1, and nonmatching memory source 1 unless APX NDD allows it.
- Branch expansion routes vector equality/inequality to PTEST or AVX512 compare plus KORTEST, scalar FP to `ix86_expand_fp_compare`, scalar integer to `ix86_expand_int_compare`, and wide DImode/TImode comparisons on 32-bit targets to split compare/jump sequences. Wide ordered comparisons may use compare-low plus subtract-with-borrow on the high half to synthesize flags.
- FP compare expansion prepares operands, picks COMI, SAHF, or arithmetic status-word decoding based on `ix86_fp_comparison_strategy`, then returns a flags predicate that callers embed in branch, setcc, cmov, or arithmetic-with-carry patterns.
- Conditional move expansion has several optimization tiers: constant true/false arms via sbb/setcc/lea sequences, sign-bit special cases, recursive constant-mask forms, direct CMOV forms, SSE min/max recognition, vector compare masks, and logical blends.
- Vector compare expansion canonicalizes unsupported comparisons into supported EQ/GT/GTU forms, sometimes negating the final mask. Unsigned vector comparisons are converted with min/equality, sign-bit biasing, or saturating subtraction depending on element mode and available ISA.
- Vector permutation expansion tries the strongest available operation first: AVX512 one-input permutes, AVX512 `vpermt2`, AVX2 variable permutes, AVX variable `vpermil`, XOP `vpperm`, then SSSE3 `pshufb` plus merge. Two-input shuffles independently shuffle each source and blend based on the original mask.
- Long moves and multiword shifts split values into addressable parts, choose copy order to avoid clobbering source addresses, and emit mode-specific shld/shrd/rcr/cmove adjustment sequences.
- Stringop helpers build prologues, loops, epilogues, REP operations, and small-block special cases. They frequently rewrite destination/source pointers and count registers, maintain memory alignment/size metadata, and use labels to dispatch between small and large paths.

## State And Side Effects

This chunk is entirely side-effect oriented: almost every routine emits RTL instructions, labels, notes, or barriers into the current function stream.

State touched or depended on includes:

- Current RTL stream state via `emit_insn`, `emit_move_insn`, `emit_jump_insn`, `emit_label`, `emit_barrier`, `emit_note`, `start_sequence`, and `end_sequence`.
- Condition-code state through explicit `FLAGS_REG` registers in `CCmode`, `CCZmode`, `CCCmode`, `CCGCmode`, `CCGZmode`, `CCNOmode`, and `CCFPmode`.
- Machine and optimization flags such as `TARGET_64BIT`, `TARGET_AVX`, `TARGET_AVX2`, `TARGET_AVX512F`, `TARGET_AVX512VL`, `TARGET_AVX512BW`, `TARGET_AVX512VBMI`, `TARGET_SSE*`, `TARGET_XOP`, `TARGET_APX_NDD`, `TARGET_CMOVE`, `TARGET_INTER_UNIT_MOVES_TO_VEC`, `TARGET_USE_MOV0`, `TARGET_USE_RCR`, `TARGET_IAMCU`, `TARGET_MACHO`, `TARGET_PECOFF`, `TARGET_TLS_DIRECT_SEG_REFS`, `optimize`, `optimize_size`, `flag_pic`, `flag_rounding_math`, `flag_trapping_math`, `flag_finite_math_only`, and `flag_signed_zeros`.
- Cost and policy globals including `ix86_cost`, `ix86_size_cost`, `ix86_stringop_alg`, `fixed_regs`, `MOVE_MAX`, and `BRANCH_COST`.
- Function state through `cfun`, especially `cfun->machine->by_pieces_in_use` while using `move_by_pieces` or `store_by_pieces`.
- Memory metadata through `set_mem_align`, `set_mem_size`, `clear_mem_size`, `change_address`, `adjust_address`, `offset_address`, `adjust_automodify_address_nv`, and `replace_equiv_address`.
- Operand arrays are frequently mutated in place, especially in move, compare, vcond, long-move, and stringop helper APIs.
- Global `ix86_last_zero_store_uid` is declared for zero-store peephole coordination, though this chunk only defines the storage.

## Dependencies

The chunk depends heavily on GCC RTL, target, and machine-description infrastructure:

- Core RTL types and builders: `rtx`, `rtx_insn`, `rtx_code_label`, `machine_mode`, `rtvec`, `gen_rtx_*`, `copy_rtx`, `lowpart_subreg`, `gen_lowpart`, `gen_highpart`, `simplify_gen_subreg`, `simplify_subreg`, `force_reg`, `force_operand`, `copy_to_mode_reg`, `validize_mem`, and `force_const_mem`.
- Predicates and mode queries from the GCC backend and i386 target: `MEM_P`, `REG_P`, `CONST_INT_P`, `CONST_VECTOR_P`, `VECTOR_MODE_P`, `INTEGRAL_MODE_P`, `SCALAR_FLOAT_MODE_P`, `SSE_REG_MODE_P`, `standard_sse_constant_p`, `standard_80387_constant_p`, `ix86_hardreg_mov_ok`, `ix86_pre_reload_split`, and many target-specific operand predicates.
- i386 machine-description generated functions such as `gen_add3_carry`, `gen_x86_shld`, `gen_x86_64_shrd`, `gen_avx2_permvarv8si`, `gen_ssse3_pshufbv16qi3`, `gen_rep_mov`, `gen_rep_stos`, `gen_strmov`, `gen_strset`, and many SSE/AVX/AVX512 compare, blend, unpack, extract, and shift patterns.
- Target address and ABI helpers: `legitimize_tls_address`, `ix86_force_load_from_GOT_p`, `legitimize_pic_address`, `legitimize_pe_coff_symbol`, Mach-O PIC helpers, `ix86_decompose_address`, and address-space predicates.
- Generic expansion helpers: `expand_simple_binop`, `expand_simple_unop`, `expand_binop`, `emit_store_flag`, `emit_cmp_and_jump_insns`, `convert_modes`, `convert_move`, `move_by_pieces`, `store_by_pieces`, and optab lookup through `optab_handler`.
- Floating-point semantic helpers and constants: `REAL_VALUE_TYPE`, `real_ldexp`, `const_double_from_real_value`, `HONOR_NANS`, `HONOR_SIGNED_ZEROS`, `TARGET_IEEE_FP`, and compare-code transforms.
- Later-file helpers are referenced before definition, including `ix86_expand_vector_init_duplicate`, `ix86_expand_vector_init_one_nonzero`, `ix86_expand_vector_extract`, and `ix86_expand_sse_fabs`.

## Risks And Edge Cases

- Operand overlap is a recurring correctness risk. `split_double_concat`, `ix86_split_long_move`, and stringop prologue code contain explicit logic to avoid invalidating memory addresses or overwriting source halves too early.
- Volatile and nonoffsettable memory require special handling. `split_double_mode` bypasses `simplify_subreg` limitations for volatile MEMs, while `ix86_split_to_parts` only accepts nonoffsettable MEMs when they are pushes.
- FP compare lowering is sensitive to NaNs, trapping math, signed zeros, target IEEE behavior, and whether the selected strategy uses COMI, SAHF, or arithmetic status-word decoding. Reversing conditions can become illegal under trapping NaN semantics.
- Vector compare and vcond logic depends on exact ISA availability. Incorrect feature gating around AVX512 masks, AVX512BW/VL, SSE4.1/SSE4.2, XOP, or AVX2 would cause illegal patterns or missed fallbacks.
- Memory size and alignment metadata are actively rewritten in stringop helpers. Incorrect updates can affect later alias analysis, scheduling, and by-pieces expansion.
- REP string operations require generic address spaces and fixed registers to be available. `alg_usable_p` rejects non-default destination address spaces and fixed CX/DI/AX/SI cases, but final algorithm choice continues after this chunk.
- Multiword shifts must handle constant counts, variable counts, counts crossing the half-width boundary, and special values such as 0, 1, half width, and full-width minus one. Several paths rely on flags produced by carry-generating patterns.
- Some expansion paths intentionally emit flag clobbers to prevent invalid combines or to reflect instruction behavior. Consumers must preserve the condition-code mode expectations.
- The vector permutation code uses fixed-size local arrays sized for expected maximum element counts. The code asserts `w <= 64`; maintaining that invariant is important as wider modes are added.
- Stringop small-block paths copy both beginning and ending ranges for sizes in `[SIZE, 2*SIZE-1]`; the overlapping-copy assumptions are deliberate and require correct min/max count reasoning from callers.

## Unresolved Cross-Chunk References

- `decide_alg` begins at the end of this chunk and continues beyond line 9221. Its final handling of `libcall`, REP variants, loop variants, dynamic checks, `noalign`, recursion, and user-selected stringop policies is unresolved here.
- The main public stringop expander `ix86_expand_set_or_cpymem` appears later in the file and is needed to understand how the prologue, epilogue, REP, loop, and `decide_alg` helpers are sequenced.
- The later `ix86_expand_movmem`, string compare, strlen, call expansion, builtin expansion, vector initialization, FP math, vector permute constant, ternlog, and atomic-loop sections are outside this chunk but are referenced directly or indirectly by helpers defined here.
- `ix86_expand_vector_init_duplicate`, `ix86_expand_vector_init_one_nonzero`, and `ix86_expand_vector_extract` are called in this chunk but defined later; their exact fallback behavior affects constant broadcast and conversion paths.
- `ix86_expand_sse_fabs` is forward-declared here and used by unsigned-SI-to-DF conversion, but its implementation is outside this chunk.
- `struct expand_vec_perm_d` and many vector permutation constant paths are only partially visible through calls in this chunk; full constant-permutation behavior requires later sections.
