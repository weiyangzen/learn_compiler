# Research: sources/gcc/gcc/config/i386/i386-expand.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d386eef39325_0001: lines 1-9221
- chunk_4cfd4162b6e5_0002: lines 9222-18007
- chunk_ad06d219381c_0003: lines 18008-27924
- chunk_2a4ee6914ef1_0004: lines 27925-28267

## Synthesized Findings

### chunk_d386eef39325_0001 lines 1-9221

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


### chunk_4cfd4162b6e5_0002 lines 9222-18007

# Chunk Research: chunk_4cfd4162b6e5_0002

Source: `sources/gcc/gcc/config/i386/i386-expand.cc`  
Line range: 9222-18007

## Scope Notes

This chunk starts inside the tail of `decide_alg` and ends inside `ix86_expand_vector_init_one_nonzero`. It covers the bulk of x86 string/memory expansion, call expansion, builtin expansion dispatch, and the first vector broadcast/initialization helpers. Definitions called from this range but located before or after it are noted as cross-chunk references.

## APIs And Entry Points

- `decide_alignment(int align, enum stringop_alg alg, int expected_size, machine_mode move_mode)` chooses destination alignment for string operations, with special PentiumPro REP behavior, size optimization, already-known alignment, and tiny-block exceptions.
- `promote_duplicated_reg(machine_mode mode, rtx val)` and `promote_duplicated_reg_to_size(...)` materialize repeated-byte scalar or vector values for memset paths, using constants, shifts/ORs, multiplication, or `ix86_expand_vector_init_duplicate`.
- `ix86_copy_addr_to_reg(rtx addr)` canonicalizes memory addresses into pointer registers, including x32 DImode-to-SImode TLS truncation through a subreg.
- `ix86_expand_set_or_cpymem(...)` is the main inline expansion API for memcpy/memset-like operations. It selects an algorithm, emits prologue/alignment logic, optional dynamic libcall fallback, loop/REP/vector body, and epilogue.
- `ix86_expand_movmem(rtx operands[])` expands memmove in 64-bit non-size-optimized builds using overlapping loads/stores, unrolled cases, and direction-dependent loops for large overlapping regions.
- `ix86_expand_cmpstrn_or_cmpmem(...)` expands `strncmp`/`memcmp` with REP compare only under `TARGET_INLINE_ALL_STRINGOPS` and strict register/string-constant constraints.
- `ix86_expand_strlen(...)` and `ix86_expand_strlensi_unroll_1(...)` expand an inline unrolled strlen loop for zero-terminated strings when enabled and profitable.
- `construct_plt_address(rtx symbol)` computes large-model x86-64 PIC PLT addresses.
- `ix86_expand_call(...)` expands direct/indirect calls, PIC/PLT call targets, x32 GOT handling, ABI-specific clobbers, sanitizer pointer untagging, and call usage notes.
- `ix86_split_simple_return_pop_internal(rtx popc)` lowers 32-bit simple-return-with-pop into pop, stack adjust, CFA notes, and indirect return.
- Builtin helpers include `safe_vector_operand`, `ix86_expand_binop_builtin`, `ix86_expand_multi_arg_builtin`, `ix86_expand_unop_vec_merge_builtin`, `ix86_expand_sse_compare`, `ix86_ssecom_setcc`, `ix86_expand_sse_comi`, `ix86_expand_sse_round`, `ix86_expand_sse_round_vec_pack_sfix`, `ix86_expand_sse_ptest`, `ix86_expand_sse_pcmpestr`, `ix86_expand_sse_pcmpistr`, `fixup_modeless_constant`, `ix86_expand_unsigned_small_int_cst_argument`, `ix86_expand_args_builtin`, `ix86_expand_special_args_builtin`, and `get_element_number`.
- Vector wrapper helpers `ix86_expand_vec_init_builtin`, `ix86_expand_vec_ext_builtin`, and `ix86_expand_vec_set_builtin` bridge x86 MMX/SSE builtins to vector init/extract/set routines.
- `ix86_check_builtin_isa_match(...)` validates builtin ISA requirements, including shared alternatives such as SSE/3DNow, FMA/FMA4, AVX512VL plus newer ISA2 variants, and MMX-with-SSE substitutions.
- `ix86_expand_carry(rtx arg)` emits carry-flag setup from a runtime or constant argument.
- `ix86_expand_builtin(...)` is the central builtin expander dispatcher for CPU queries, ISA checks, special-case builtins, descriptor-table builtins, and final unreachable diagnostics.
- Vector broadcast and duplicate helpers begin with `enum ix86_vec_bcast_alg`, `ix86_vec_bcast_map_simode`, `ix86_vec_bcast_map_simode_cmp`, `ix86_vector_duplicate_simode_const`, `ix86_vector_duplicate_value`, `get_mode_wider_vector`, and `ix86_expand_vector_init_duplicate`.
- `ix86_expand_vector_init_one_nonzero(...)` begins in this chunk and continues past line 18007.

## Control Flow

`ix86_expand_set_or_cpymem` first normalizes alignment and size facts, rejects huge constant counts, obtains address spaces, and asks `decide_alg` for an inline strategy. It then maps algorithms to move modes and unroll factors, computes `size_needed`, performs pending stack adjustment if a dynamic libcall branch may be emitted, and decides alignment. The body is structured as guarded prologue, optional misaligned prologue/epilogue, optional runtime libcall dispatch, alignment prologue, main body, and epilogue. Main bodies route to `expand_set_or_cpymem_via_loop`, `expand_set_or_cpymem_via_rep`, or vector-loop variants. Epilogues route to `expand_setmem_epilogue_via_loop`, `expand_setmem_epilogue`, or `expand_cpymem_epilogue`.

`ix86_expand_movmem` uses a different memmove-oriented strategy. It refuses 32-bit and size-optimized code, chooses a usable move mode from `MOVE_MAX` and probable max size, fully unrolls known-size moves when possible, then emits size-range branches for `< MOVE_MAX`, `<= 2 * MOVE_MAX`, `<= 4 * MOVE_MAX`, `<= 8 * MOVE_MAX`, and larger cases. Large cases compare source and destination addresses, copy forward or backward in 4-vector chunks, and pre-load the opposite end so overlapping source/destination ranges are not corrupted.

The string compare and strlen expanders are conservative. `ix86_expand_cmpstrn_or_cmpmem` rejects most `strncmp` cases unless a constant string bounds the scan, then emits compare patterns and sign-extends the result. `ix86_expand_strlen` delegates to an unrolled 4-byte-at-a-time loop only for zero EOS, inline-all-stringops, and optimization level above 1.

`ix86_expand_call` transforms call targets before emitting `CALL`. It records recursive self-calls, rejects direct calls to interrupt routines, handles PIC/PLT/no-PLT/Mach-O/large-model/x32 GOT forms, sets `%al` for SysV vector argument count, un-tags indirect HWASAN code pointers, builds call/pop parallel RTX if needed, and adds clobber/use notes for no-caller-saved, no-callee-saved, MS ABI, MS-to-SysV thunks, and Mach-O lazy resolver behavior.

Builtin expansion is layered. `ix86_expand_builtin` handles CPU builtins and ISA checking first, then many named special cases directly. If no direct case matches, it routes descriptor ranges to `ix86_expand_special_args_builtin`, `ix86_expand_args_builtin`, `ix86_expand_sse_comi`, `ix86_expand_round_builtin`, PCMP string helpers, or `ix86_expand_multi_arg_builtin`. The helper expanders typically derive operand modes from `insn_data[icode]`, expand tree arguments to RTX, validate immediates, force operands to required registers/memory, emit `GEN_FCN(icode)` patterns, and return the target or zero for void/store builtins.

Vector duplicate control flow first attempts table-driven constant materialization for SImode vectors, then generic `vec_duplicate` recognition, then forced register or constant-pool memory operands. `ix86_expand_vector_init_duplicate` contains mode-specific fast paths, MMX gating, AVX/AVX512/SSE alternatives, recursive widening for narrow integer constants, VEC_CONCAT composition for wider vectors without direct ISA support, and permutation-based broadcasts for some SSE2 cases. The final function in the chunk, `ix86_expand_vector_init_one_nonzero`, has only its setup and early cases visible here; it chooses direct vector-set support for many modes, otherwise starts fallback construction for one nonzero element.

## State And Data

- The string expansion path mutates `count_exp`, `count`, `min_size`, `max_size`, `destreg`, `srcreg`, `dst`, and `src` as prologues and loops consume bytes and update aliasing information.
- Labels such as `label`, `jump_around_label`, `done_label`, range labels, and loop labels encode generated control flow; `LABEL_NUSES` is set for some epilogue labels.
- Global target flags and tuning state heavily influence decisions: `TARGET_INLINE_ALL_STRINGOPS`, `TARGET_INLINE_STRINGOPS_DYNAMICALLY`, `TARGET_ALIGN_STRINGOPS`, `TARGET_MISALIGNED_MOVE_STRING_PRO_EPILOGUES`, `TARGET_64BIT`, `TARGET_SSE*`, `TARGET_AVX*`, `TARGET_AVX512*`, `optimize`, `optimize_size`, `optimize_for_speed`, `ix86_cost`, `ix86_cmodel`, `flag_pic`, and ABI macros.
- Call expansion updates `cfun->machine->recursive_function` and may set `cfun->machine->call_ms2sysv`; it also emits `CALL_INSN_FUNCTION_USAGE`.
- Builtin expansion reads builtin descriptor tables (`bdesc_args`, `bdesc_special_args`, `bdesc_pure_args`, `bdesc_comi`, `bdesc_round_args`, `bdesc_pcmpestr`, `bdesc_pcmpistr`, `bdesc_multi_arg`, `bdesc_cet`) and `ix86_builtins_isa`.
- `ix86_vec_bcast_map_simode` is a sorted static table mapping 32-bit repeated constants to algorithms such as PXOR, PCMPEQ, PABSB, PADDB, word/dword shifts, and shift arguments. It must remain sorted for `bsearch`.
- Many routines construct and depend on RTL condition-code state in `FLAGS_REG`, using modes such as `CCZmode`, `CCCmode`, `CCFPmode`, and `QImode` strict-low-part setcc results.

## Dependencies

- GCC RTL construction/emission APIs: `gen_rtx_*`, `emit_insn`, `emit_jump_insn`, `emit_call_insn`, `emit_move_insn`, `emit_cmp_and_jump_insns`, `emit_label`, `emit_barrier`, `expand_simple_binop`, `expand_binop`, `copy_to_mode_reg`, `force_reg`, `change_address`, `offset_address`, `adjust_address`, and aliasing/address helpers.
- Machine description generated functions and predicates: many `gen_*`, `CODE_FOR_*`, `code_for_*`, `GEN_FCN`, `insn_data`, `recog_memoized`, and operand predicates.
- Tree and builtin metadata APIs: `CALL_EXPR_ARG`, `TREE_TYPE`, `TREE_CODE`, `DECL_MD_FUNCTION_CODE`, `lookup_attribute`, `fndecl_built_in_p`, `gimple_call_*`, `MEM_EXPR`, and type/vector helpers.
- External stringop helpers outside this chunk include `alg_usable_p`, `any_alg_usable_p` setup, `expand_set_or_cpymem_prologue_epilogue_by_misaligned_moves`, `expand_set_or_cpymem_prologue`, `expand_set_or_cpymem_constant_prologue`, `expand_set_or_cpymem_via_loop`, `expand_set_or_cpymem_via_rep`, `expand_setmem_epilogue*`, and `expand_cpymem_epilogue`.
- Vector init/extract/set helpers referenced here but outside this chunk include `ix86_expand_vector_init`, `ix86_expand_vector_extract`, `ix86_expand_vector_set`, `expand_vec_perm_1`, and `expand_vec_perm_broadcast_1`.

## Risks

- The chunk has several mid-function boundaries. The initial `decide_alg` state and the tail of `ix86_expand_vector_init_one_nonzero` are outside this report range, so invariants for those functions are only partially visible.
- String operation correctness depends on tightly coordinated `count_exp`, `min_size`, `max_size`, alignment, and aliasing updates. Off-by-one errors in prologue or epilogue sizing could copy past bounds or skip bytes.
- Dynamic libcall branching must occur after pending stack adjustments; otherwise only the libcall path could see stack fixes. The function explicitly calls `do_pending_stack_adjust`, making this a known hazard.
- Memmove overlap handling relies on loading all source chunks before stores for small ranges, and preloading the protected edge for large forward/backward loops. Changing register pressure, move mode selection, or direction tests could corrupt overlapping moves.
- Builtin expanders accept many immediate fields with mode-specific diagnostics. Incorrect predicate/mode selection can silently emit wrong RTX, trigger ICEs, or misdiagnose valid intrinsics.
- Several paths force specific hard registers, especially keylocker and call ABI code. These depend on target ABI and instruction semantics and are sensitive to clobber modeling.
- `ix86_vector_duplicate_value` temporarily mutates emitted insn sources and saves/restores `recog_data`; this protects splitter contexts, but any future early return around the restore would be risky.
- `ix86_vec_bcast_map_simode` lookup requires sorted keys. Adding constants out of order would break optimized broadcast selection.
- Some memory builtins manually improve alignment metadata. Overstating alignment for instructions that do not actually guarantee aligned pointers could lead to invalid combined instructions or faulting code.

## Unresolved Cross-Chunk References

- The beginning of `decide_alg`, including `algs`, `any_alg_usable_p`, `max`, and algorithm table setup, is before line 9222.
- Low-level string expansion helpers used by `ix86_expand_set_or_cpymem` are outside this chunk and need separate review for exact byte-copy semantics.
- `ix86_expand_round_builtin`, referenced by descriptor dispatch, is not defined in this range.
- Descriptor arrays and builtin function type enums are defined elsewhere; this chunk shows dispatch use but not table population.
- The rest of `ix86_expand_vector_init_one_nonzero` after line 18007 must be reviewed to understand all fallback paths for one-nonzero vector construction.
- Later vector permutation helpers (`expand_vec_perm_*`) are only forward-declared or called here; their behavior is cross-chunk.


### chunk_ad06d219381c_0003 lines 18008-27924

# Chunk Research: chunk_ad06d219381c_0003

Source path: `sources/gcc/gcc/config/i386/i386-expand.cc`
Line range: 18008-27924

## Scope

This chunk covers a large middle-to-late section of the i386 RTL expansion implementation. It starts inside the tail of `ix86_expand_vector_init_one_nonzero`, then defines vector initialization, vector element set/extract, vector reductions, i387/SSE scalar math expansion helpers, the main x86 constant vector permutation recognizer/expander, byte/word vector operation widening helpers, widening multiply helpers, CET `notrack` classification, SSE2 integer absolute value, `pextr`/`pinsr` expansion, reduction splitting, divmod library-call expansion, compare-exchange loop expansion, APX conditional compare generation, broadcast-memory recognition, and ternary-logic recognition/expansion. The range ends inside `ix86_expand_ternlog`, so the final ternlog emission path is incomplete in this chunk.

## APIs And Entry Points

Visible externally callable helpers include:

- `ix86_expand_vector_init`, `ix86_expand_vector_set_var`, `ix86_expand_vector_set`, and `ix86_expand_vector_extract` for constructing vectors and mutating or reading elements.
- `ix86_expand_reduc` and `ix86_split_reduction` for horizontal reductions and reduction-mode splitting.
- `ix86_emit_fp_unordered_jump` and the `ix86_emit_i387_*` family for XFmode transcendental and rounding-related sequences.
- `ix86_expand_lround`, `ix86_expand_lfloorceil`, `ix86_expand_rint`, `ix86_expand_floorceil`, `ix86_expand_floorceildf_32`, `ix86_expand_trunc`, `ix86_expand_truncdf_32`, `ix86_expand_round`, `ix86_expand_rounddf_32`, and `ix86_expand_round_sse4` for scalar SSE/i387 rounding operations.
- `ix86_vectorize_vec_perm_const`, `ix86_expand_vec_extract_even_odd`, and the local `ix86_expand_vec_interleave` wrapper for target vectorizer shuffle expansion.
- `ix86_expand_vecop_qihi_partial`, `ix86_expand_vecop_qihi`, `ix86_expand_mul_widen_evenodd`, `ix86_expand_mul_widen_hilo`, `ix86_expand_sse2_mulv4si3`, and `ix86_expand_sse2_mulvxdi3` for vector arithmetic expansion where native operations are missing or need lane reshaping.
- `ix86_notrack_prefixed_insn_p`, `ix86_expand_sse2_abs`, `ix86_expand_pextr`, `ix86_expand_pinsr`, `ix86_expand_divmod_libfunc`, `ix86_expand_atomic_fetch_op_loop`, `ix86_expand_cmpxchg_loop`, `ix86_expand_fast_convert_bf_to_sf`, `ix86_gen_ccmp_first`, `ix86_gen_ccmp_next`, `ix86_ternlog_idx`, `ix86_ternlog_leaf_p`, `ix86_ternlog_operand_p`, and the beginning of `ix86_expand_ternlog`.

Most helper APIs consume or produce GCC RTL (`rtx`, `rtx_insn`, `rtx_code_label`), `machine_mode`, and target feature predicates such as `TARGET_SSE4_1`, `TARGET_AVX2`, `TARGET_AVX512F`, `TARGET_AVX512BW`, `TARGET_XOP`, `TARGET_MMX_WITH_SSE`, and `TARGET_APX_CCMP`. They emit instruction patterns through generated `gen_*` functions from the x86 machine descriptions.

## Control Flow

Vector initialization first classifies inputs in `ix86_expand_vector_init`: mismatched element counts are treated as concatenation of sub-vectors; all-zero constants become a direct zero move; all-same values try duplicate/broadcast expansion; all-constant vectors are loaded as `CONST_VECTOR`; one variable element tries constant-pool plus `vec_set`; otherwise `ix86_expand_vector_init_general` builds the vector by recursive concatenation, interleaving, or packing scalar words into integer temporaries. HF/BF and narrow QI/HI modes are often recast through integer modes to reuse existing instructions.

Element set/extract control flow is mode and ISA gated. Small two-element vectors use `VEC_CONCAT` around an extracted peer element; SSE4.1 and AVX512 paths prefer `VEC_MERGE` or masked blend instructions; wider vectors recurse on extracted halves or quarters; unsupported cases spill the vector to a stack temporary, update or read a scalar slot, and reload.

Reduction expansion repeatedly calls `emit_reduc_half` to move the upper half of the current vector into the lower half, then applies the caller-provided binary reduction pattern until one element-width remains. `emit_reduc_half` selects shuffles, shifts, `vperm2*`, or AVX512 lane shuffles depending on vector width and mode.

The scalar math helpers expand high-level libm-like operations into explicit RTL sequences. The i387 hyperbolic/inverse/log helpers create temporaries, emit x87 elementary operations, use labels and conditional jumps for sign handling, and preserve target results with `emit_move_insn`. The SSE rounding helpers generally compute absolute values, compare against `2**mantissa_bits`, perform arithmetic compensation, restore signs through `ix86_sse_copysign_to_positive`, and use labels to leave large inputs unchanged.

The vector permutation subsystem is a cost-ordered dispatcher. `ix86_vectorize_vec_perm_const` validates mode support, converts HF/BF modes to same-width HI modes, canonicalizes one-operand vs two-operand selectors, optionally does testing-only feasibility with dummy registers, then calls `ix86_expand_vec_perm_const_1`. That dispatcher tries single-instruction patterns first, then two-instruction, three-instruction, four-instruction, and longer fallback sequences. It uses `expand_vselect` and `expand_vselect_vconcat` as generic recognizer probes backed by a cached synthetic `vselect_insn`, and many specialized recognizers for blends, `insertps`, `movss/movsd`, `vpermil`, `pshufb`, `palignr`, interleave, `vperm2f128`, `pblendv`, even/odd extraction, byte shifts, pack/truncate sequences, and AVX512 `vpermt2`/`vpermi2`-style paths.

The QI-to-HI vector operation helpers implement byte multiplication and shifts by widening to word vectors, performing the operation, then narrowing or permuting even elements back. They prefer direct constant-shift tricks, AVX512BW truncation when available and profitable, and otherwise split low/high halves and reassemble via the same permutation engine.

The atomic helpers expand fetch-op and compare-exchange into an explicit load/compare/cmpxchg loop. `ix86_expand_cmpxchg_loop` first loads memory, skips `cmpxchg` if the loaded value differs from expected, emits single- or doubleword compare-and-swap, sets a QImode success flag from flags, and either exits or pauses and branches back to the loop label.

The APX conditional-compare helpers build preparatory operand-expansion sequences separately from generation sequences. `ix86_gen_ccmp_first` handles the first scalar compare and rejects unsupported modes or ordered/unordered FP compares; `ix86_gen_ccmp_next` appends integer ccmp instructions conditioned on the prior comparison and boolean connective.

Ternlog recognition recursively maps registers, memory, constants, `NOT`, `AND`, `IOR`, `XOR`, and existing `UNSPEC_VTERNLOG` nodes to an 8-bit truth-table index. The visible part of `ix86_expand_ternlog` first simplifies degenerate truth tables into constants, moves, `AND`, `IOR`, `XOR`, or `ANDNOT` when side effects allow, then begins canonicalizing operands and constant-vector broadcasts for the full ternlog emission path that continues after this chunk.

## State

The chunk uses local `struct expand_vec_perm_d` instances as the primary shuffle state: `target`, `op0`, `op1`, `vmode`, `nelt`, `perm[]`, `one_operand_p`, and `testing_p`. Helpers mutate this state aggressively, including operand swapping, selector normalization, mode recasting to wider integer vectors, and temporary target replacement.

The only visible persistent static state is `static GTY(()) rtx_insn *vselect_insn`, a cached dummy instruction initialized by `init_vselect_insn` and reused for `recog_memoized` probing of `VEC_SELECT` and `VEC_SELECT` over `VEC_CONCAT`.

Most other state is emitted RTL state: fresh pseudo registers from `gen_reg_rtx`, labels from `gen_label_rtx`, stack temporaries from `assign_stack_temp`, constant-pool memory from `force_const_mem`, and active instruction streams managed by `start_sequence`, `end_sequence`, `push_to_sequence`, `emit_insn`, `emit_jump_insn`, and `emit_label`.

Target feature flags and tuning flags drive most decisions. Examples include `TARGET_INTER_UNIT_MOVES_TO_VEC`, `TARGET_SSE_REDUCTION_PREFER_PSHUF`, `TARGET_PREFER_AVX128`, `TARGET_PREFER_AVX256`, `TARGET_USE_SAHF`, `flag_rounding_math`, `flag_cf_protection`, `flag_cet_switch`, `HONOR_NANS`, and `HONOR_SIGNED_ZEROS`.

## Dependencies

The code depends on GCC RTL construction and simplification APIs, including `gen_rtx_*`, `emit_*`, `expand_simple_binop`, `expand_binop`, `expand_unop`, `expand_fix`, `expand_float`, `force_reg`, `copy_to_reg`, `lowpart_subreg`, `gen_lowpart`, `simplify_gen_subreg`, `validize_mem`, and condition/label helpers.

It depends on generated x86 machine-description expanders such as `gen_vec_interleave_*`, `gen_vec_extract_*`, `gen_vec_set_*`, `gen_sse*_pshuf*`, `gen_avx*_perm*`, `gen_avx512*_blend*`, `gen_atomic_compare_and_swap*`, `gen_setcc_*`, and many vector arithmetic patterns. The report cannot validate those patterns because their definitions are outside this chunk.

The vector permutation logic depends on `MAX_VECT_LEN`, `vec_perm_indices`, `GET_MODE_*` queries, vector mode relations, `recog_memoized`, and the shape of `struct expand_vec_perm_d`, whose definition is outside this line range.

Scalar math and rounding helpers depend on GCC real arithmetic utilities (`REAL_MODE_FORMAT`, `real_2expN`, `real_arithmetic`, `const_double_from_real_value`) and on target flags determining FP exception, NaN, and signed-zero behavior.

The ternlog logic depends on operand predicates such as `bcst_mem_operand`, `bcst_vector_operand`, `memory_operand`, `register_operand`, `vector_all_ones_operand`, `side_effects_p`, and on AVX512 broadcast legality via `VALID_BCST_MODE_P`.

## Risks And Edge Cases

The line range starts and ends mid-function. The preceding part of `ix86_expand_vector_init_one_nonzero` and the trailing part of `ix86_expand_ternlog` are required to understand those two functions completely.

Permutation expansion is sensitive to selector normalization. Many helpers mutate `d->perm`, `d->op0`, `d->op1`, `d->target`, and `d->vmode`; incorrect reuse after a failed recognizer could produce wrong-code. The dispatcher mitigates this by copying `expand_vec_perm_d` for speculative paths and by wrapping probes in temporary instruction sequences, but this remains a high-risk area.

Several paths rely on lane-local restrictions. `pshufb`, `palignr`, AVX2 256-bit lane behavior, and AVX512 BW/VL availability are explicitly checked. A missing lane check would silently choose an instruction that cannot implement the requested cross-lane permutation.

Many optimizations distinguish testing mode from emitting mode. Testing mode sometimes returns true based on ISA-wide coverage assumptions without building the exact sequence, so those assumptions must remain aligned with the later emitting paths.

Byte and halfword operation expansion uses widening, truncation, subregs, and even-element extraction. Risks include signed vs unsigned unpack mismatches, arithmetic right shift sign handling, shift counts at or above element width, and mode-specific AVX512VL/BW availability.

Floating rounding helpers are sensitive to NaNs, infinities, signed zero, and `flag_rounding_math`. Several branches intentionally preserve original operands for large magnitudes and restore signs after arithmetic transformations.

Atomic compare-exchange expansion manually reasons about flags and loop structure. The relaxed path that skips `cmpxchg` when memory differs from expected must preserve both the returned old value and the success boolean, including doubleword low/high comparisons.

Ternlog expansion must avoid duplicating side effects and volatile memory references. The visible code tests `side_effects_p`, `MEM_VOLATILE_P`, and `volatile_ok`, and it intentionally prefers simpler binary instructions for simple expressions. The cut-off prevents confirming the final emitted ternlog instruction selection in this chunk.

## Unresolved Cross-Chunk References

Lines before 18008 contain the beginning of `ix86_expand_vector_init_one_nonzero`, plus likely definitions for vector duplicate helpers, SSE unpack helpers, comparison helpers, and `struct expand_vec_perm_d`.

The generated `gen_*` instruction patterns and predicates referenced throughout this chunk live in x86 machine-description files and generated headers outside this source slice.

The complete implementation of `ix86_expand_ternlog` continues after line 27924. The visible range reaches operand canonicalization and constant-vector broadcast handling but not the final handling for non-broadcast operands or the actual ternlog instruction emission.

Several functions call helpers not defined in this chunk, including `ix86_expand_vector_init_duplicate`, `ix86_expand_int_vcond`, `ix86_expand_sse_movcc`, `ix86_expand_vector_logical_operator`, `ix86_expand_vec_perm_vpermt2`, `ix86_expand_sse_cmp`, `ix86_build_signbit_mask`, `ix86_build_const_vector`, `ix86_expand_sse_unpack`, `ix86_expand_compare`, `ix86_expand_setcc`, `ix86_fp_compare_code_to_integer`, `code_for_ccmp`, and `ix86_broadcast_from_constant`. Their contracts must be resolved in other chunks before producing a full per-file report.


### chunk_2a4ee6914ef1_0004 lines 27925-28267

# Chunk Research: chunk_2a4ee6914ef1_0004

Source path: `sources/gcc/gcc/config/i386/i386-expand.cc`  
Line range: 27925-28267

## Scope

This chunk contains the end of a ternary-logic expansion helper, GF2P8AFFINE matrix constants and a matrix-loading helper, AVX2/SSE vector permutation helpers for truncation and BF16/SF conversion, the GFNI scalar bit-reversal expander, and the generated-GC include at the end of the file.

## APIs and Entry Points

- `ix86_vgf2p8affine_shift_matrix (rtx src, rtx count, enum rtx_code code) -> rtx`
  - Builds a vector constant representing an 8-bit GF2P8AFFINE matrix for byte-wise shifts or rotates.
  - Supported `code` values are `ASHIFT`, `ASHIFTRT`, `LSHIFTRT`, `ROTATE`, and `ROTATERT`.
  - Requires `count` to be an integer RTX with nonzero low 3 bits; `shift = INTVAL (count) & 7` must be in `[1, 7]`.
  - Returns a forced register containing a `CONST_VECTOR` in the same machine mode as `src`.

- `ix86_expand_trunc_with_avx2_noavx512f (rtx output, rtx input, machine_mode cvt_mode) -> void`
  - Emits a vector permutation sequence to narrow a vector without AVX512F support, for example `v4di -> v4si`.
  - Constructs an `expand_vec_perm_d` descriptor and delegates to `ix86_expand_vec_perm_const_1`.
  - Emits the lowpart of the permutation target into `output`.

- `ix86_expand_vector_sf2bf_with_vec_perm (rtx dest, rtx src) -> void`
  - Implements SF-to-BF vector truncation using vector permutation.
  - Handles `V16SFmode`, `V8SFmode`, and `V4SFmode`, mapping them to `V32BFmode`, `V16BFmode`, and `V8BFmode`.
  - Uses `targetm.vectorize.vec_perm_const` with a one-input permutation.

- `ix86_expand_vector_bf2sf_with_vec_perm (rtx dest, rtx src) -> void`
  - Implements BF-to-SF vector extension using vector permutation.
  - Handles `V16BFmode`, `V8BFmode`, and `V4BFmode`, mapping them to `V32BFmode`, `V16BFmode`, and `V8BFmode`.
  - Uses a zero vector as operand 0 and source data as operand 1, with a two-input permutation.

- `ix86_expand_gfni_bitreverse (rtx dest, rtx src) -> void`
  - Implements `bitreverse<mode>2` using the GFNI `gf2p8affineqb` operation plus byte swaps and lane extraction.
  - Supports scalar integer modes visible from the control flow: `QI`, `HI`, `SI`, `DI`, likely `TI`, and word-size-dependent larger-than-word modes.

## Constants and Local Data

- `matrix_ashift`, `matrix_lshiftrt`, `matrix_ashiftrt`, `matrix_rotate`, and `matrix_rotatert` are `static const uint64_t[8]` lookup tables.
- Index 0 is unused/zero for all tables; valid runtime shift/rotate counts are 1 through 7 after masking by `& 7`.
- Each 64-bit matrix is later decomposed into eight byte constants with `(ma >> ((i % 8) * 8)) & 0xff`, repeated across all lanes of the destination vector mode.

## Control Flow

- Lines 27925-27930 finish a preceding helper by forcing `tmp2` into a register if needed, building a four-element `rtvec` of `tmp0`, `tmp1`, `tmp2`, and `idx`, and emitting an `UNSPEC_VTERNLOG` move into `target`.
- `ix86_vgf2p8affine_shift_matrix`:
  - Reads `mode` from `src`.
  - Masks the integer shift count to three bits and asserts it is nonzero.
  - Selects one matrix table based on the `rtx_code`.
  - Allocates an `rtvec` with one element per vector lane.
  - Fills each element with a `QImode` integer derived from the selected 64-bit matrix, cycling every 8 lanes.
  - Creates and forces a `CONST_VECTOR` into a register.
- `ix86_expand_trunc_with_avx2_noavx512f`:
  - Validates that `input` and `cvt_mode` have the same byte size, that `output` and `cvt_mode` have the same inner mode, and that `input` is register-like.
  - Creates a one-operand vector permutation over `cvt_mode`.
  - Initializes default identity indices, then maps the output elements to every `in_innersize / out_innersize` element of the widened conversion mode.
  - Asserts that `ix86_expand_vec_perm_const_1` succeeds, then emits a lowpart move to the narrower output.
- `ix86_expand_vector_sf2bf_with_vec_perm`:
  - Chooses a BF vector permutation mode that has the same total storage as the SF source reinterpreted as BF elements.
  - Builds selector indices `(2 * i + 1) % nelt`, selecting the high BF half of each SF element.
  - Reinterprets `src` as the BF permutation mode and emits a one-operand constant permutation.
  - Moves the lowpart of the permuted target to `dest`.
- `ix86_expand_vector_bf2sf_with_vec_perm`:
  - Chooses a wider BF permutation mode for the BF source.
  - Builds a two-input selector alternating from operand 0 and operand 1: even positions pull from the zero vector and odd positions pull from the source operand.
  - Emits the constant permutation and moves its lowpart into `dest`.
- `ix86_expand_gfni_bitreverse`:
  - First normalizes scalar input into a vector form suitable for `V16QImode` GFNI operation.
  - For modes larger than `UNITS_PER_WORD`, it splits the input into low/high word-sized pieces, places them in vector lanes, then interleaves low `V2DI` lanes.
  - For non-`DI` modes at or below word size, it widens sub-`SI` values through a register and inserts them into lane 0 of a `V4SImode` vector.
  - For `DI`, it concatenates the source with zero into a `V2DImode` vector.
  - Builds a constant `V16QImode` affine matrix vector containing powers of two, materializes it through constant memory, and emits `gen_vgf2p8affineqb_v16qi`.
  - For `QI`, it extracts the first `SImode` lane, takes its `QImode` lowpart, writes `dest`, and returns.
  - For other modes, it copies the GFNI result lowpart to a scalar target mode selected from `SImode`, `DImode`, or the original mode depending on size and `TARGET_64BIT`.
  - For modes larger than `UNITS_PER_WORD`, it extracts the second processed half, byte-swaps both halves, zero-extends them to the destination mode, shifts the first half up by the target precision, ORs the halves, emits the result, and returns.
  - For `HI`, it narrows the scalar target to `HImode`; for `SI`, it emits `gen_bswapsi2`; otherwise it emits a generic `BSWAP` set.

## State and Side Effects

- These helpers mutate RTL instruction stream state through `emit_move_insn` and `emit_insn`.
- Temporary compiler RTL state is allocated through `gen_reg_rtx`, `gen_rtx_*`, `gen_rtvec`, `rtvec_alloc`, `CONST0_RTX`, `force_reg`, `force_const_mem`, and `validize_mem`.
- Assertions (`gcc_assert`) and `gcc_unreachable` encode preconditions rather than recoverable runtime behavior.
- The matrix constants are static immutable file-local state.
- `#include "gt-i386-expand.h"` at the end connects this source file to GCC generated GC/root metadata.

## Dependencies

- GCC RTL primitives and modes: `rtx`, `rtvec`, `machine_mode`, `scalar_mode`, `GET_MODE`, `GET_MODE_SIZE`, `GET_MODE_INNER`, `GET_MODE_NUNITS`, `GET_MODE_PRECISION`, `QImode`, `HImode`, `SImode`, `DImode`, `TImode`, vector modes such as `V16QImode`, `V4SImode`, `V2DImode`, `V32BFmode`, `V16BFmode`, and `V8BFmode`.
- i386 expand/pattern generators: `gen_vgf2p8affineqb_v16qi`, `gen_vec_setv4si_0`, `gen_vec_interleave_lowv2di`, `gen_sse2_pshufd`, `gen_bswapdi2`, and `gen_bswapsi2`.
- Vector permutation infrastructure: `expand_vec_perm_d`, `ix86_expand_vec_perm_const_1`, `vec_perm_builder`, `vec_perm_indices`, and `targetm.vectorize.vec_perm_const`.
- Target feature and ABI globals/macros: `TARGET_64BIT`, `TARGET_SSE4_1`, and `UNITS_PER_WORD`.
- Generic RTL constants and constructors: `const0_rtx`, `CONST0_RTX`, `GEN_INT`, `gen_int_mode`, `gen_rtx_CONST_VECTOR`, `gen_rtx_VEC_CONCAT`, `gen_rtx_VEC_SELECT`, `gen_rtx_PARALLEL`, `gen_rtx_SET`, `gen_rtx_BSWAP`, `gen_rtx_ZERO_EXTEND`, `gen_rtx_ASHIFT`, and `gen_rtx_IOR`.

## Risks and Edge Cases

- `ix86_vgf2p8affine_shift_matrix` asserts that the masked count is 1 through 7. Callers must handle zero or multiples of 8 elsewhere.
- `ix86_vgf2p8affine_shift_matrix` assumes `count` is an integer constant RTX; nonconstant counts would make `INTVAL (count)` invalid.
- Matrix byte extraction cycles every eight lanes, so correctness depends on GFNI treating each byte independently and on the selected vector mode having byte lanes compatible with the constant vector.
- `ix86_expand_trunc_with_avx2_noavx512f` depends on `cvt_mode` having equal total size to the input and the output inner mode. A mismatched mode reaches `gcc_assert`.
- The truncation permutation uses `in_innersize / out_innersize`; this assumes an exact integral ratio and a narrowing operation.
- Both BF16/SF permutation helpers assert that `targetm.vectorize.vec_perm_const` succeeds. The switch limits accepted source modes, but target hook support is still required.
- The SF-to-BF helper selects odd BF halfwords from the SF bit pattern. This is a truncating bit-level conversion path, not a rounded FP conversion path in this chunk.
- `ix86_expand_gfni_bitreverse` uses different extraction sequences depending on `TARGET_SSE4_1`; non-SSE4.1 paths rely on `pshufd 0xaa` to get the needed high processed word.
- In `ix86_expand_gfni_bitreverse`, target scalar mode selection changes under `TARGET_64BIT`; sub-32-bit and non-64-bit targets route through `SImode`.
- Larger-than-word bitreverse reconstruction depends on the ordering of interleaved halves, GFNI byte output layout, byte swaps, and the final shift/OR sequence. Neighboring tests or patterns are needed to confirm the intended endian semantics for every scalar mode.

## Unresolved Cross-Chunk References

- The helper ending at lines 27925-27930 starts before this chunk; names and setup for `tmp0`, `tmp1`, `tmp2`, `idx`, `mode`, and `target` are outside the visible range.
- Call sites and machine description patterns that invoke `ix86_vgf2p8affine_shift_matrix`, `ix86_expand_trunc_with_avx2_noavx512f`, `ix86_expand_vector_sf2bf_with_vec_perm`, `ix86_expand_vector_bf2sf_with_vec_perm`, and `ix86_expand_gfni_bitreverse` are not visible here.
- Definitions and target-specific behavior for `ix86_expand_vec_perm_const_1` and the i386 `targetm.vectorize.vec_perm_const` hook are outside this chunk.
- The generated pattern functions used by `ix86_expand_gfni_bitreverse` come from GCC machine descriptions or generated headers, not this range.
- Feature gating for GFNI, AVX2, AVX512F absence, BF16 modes, and SSE4.1 is not visible here; this chunk assumes callers only enter these helpers when target features and modes are valid.
- The contents and generation contract of `gt-i386-expand.h` are not visible in this source range.

