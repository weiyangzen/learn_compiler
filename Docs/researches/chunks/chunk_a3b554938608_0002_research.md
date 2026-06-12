# Chunk Research: chunk_a3b554938608_0002

Source path: `sources/gcc/gcc/config/arm/arm.cc`
Line range: 8267-17275

## Scope Notes

This chunk begins in the tail of `legitimize_pic_address` and then covers a broad middle section of the ARM backend: stack protector TLS canary addressing, Thumb prologue helper register selection, PIC/FDPIC address materialization, ARM/Thumb address legality and address legalization, TLS model expansion, constant legality, RTX and instruction cost hooks, scheduler cost/reorder hooks, SIMD immediate/vector construction helpers, coprocessor/NEON/MVE memory predicates, load/store multiple peephole recognition and generation, inline block-copy expansion, condition-code mode selection, DImode compare expansion, reload-time halfword helpers, ABI padding/pass-in-stack decisions, and the beginning of LDRD/STRD peephole operand validation.

The requested line range ends inside `gen_operands_ldrd_strd`; that function's completion and any following users are cross-chunk references.

## APIs and Entry Points

- `arm_stack_protect_tls_canary_mem(bool reload)` emits hard thread-pointer loads and returns an `SImode` MEM at `tp + arm_stack_protector_guard_offset`.
- Thumb-1 prologue/epilogue helpers include `thumb1_prologue_unused_call_clobbered_lo_regs`, `thumb1_epilogue_unused_call_clobbered_lo_regs`, and `thumb_find_work_register`; these inspect DF live sets and pushed-register masks to find scratch registers.
- PIC/FDPIC helpers include `arm_load_pic_register`, `arm_is_segment_info_known`, and `arm_pic_static_addr`; they emit GOT, GOTOFF, or PC-relative sequences using `pic_labelno`, `UNSPEC_PIC_LABEL`, `UNSPEC_GOTSYM_OFF`, `UNSPEC_SYMBOL_OFFSET`, and FDPIC register state.
- Address predicates include `arm_address_register_rtx_p`, `arm_legitimate_address_outer_p`, `thumb2_legitimate_address_p`, `arm_legitimate_index_p`, `thumb2_legitimate_index_p`, `thumb1_base_register_rtx_p`, `thumb1_legitimate_address_p`, `thumb_legitimate_offset_p`, and the target hook wrapper `arm_legitimate_address_p`.
- Address and TLS legalization APIs include `arm_load_tp`, `legitimize_tls_address`, `arm_legitimize_address`, `thumb_legitimize_address`, and `arm_tls_referenced_p`.
- Constant and memory-force hooks include `arm_legitimate_constant_p`, `thumb_legitimate_constant_p`, `arm_legitimate_constant_p_1`, and `arm_cannot_force_const_mem`.
- Cost and scheduling hooks include `arm_rtx_costs`, `arm_insn_cost`, `arm_address_cost`, `arm_register_move_cost`, `arm_memory_move_cost`, `arm_builtin_vectorization_cost`, `arm_sched_reorder`, `arm_adjust_cost`, and branch-cost variants for default, Cortex-A5, Cortex-M, and Cortex-M7 tuning.
- SIMD/vector helpers include `vfp3_const_double_rtx`, `simd_immediate_valid_for_move`, `neon_immediate_valid_for_logic`, `neon_immediate_valid_for_shift`, `neon_output_logic_immediate`, `neon_output_shift_immediate`, `neon_pairwise_reduce`, `mve_bool_vec_to_const`, `neon_make_constant`, `neon_expand_vector_init`, `neon_lane_bounds`, `arm_const_bounds`, and `neon_element_bits`.
- Predicate helpers include `arm_coproc_mem_operand_wb`, `arm_coproc_mem_operand`, `arm_coproc_mem_operand_no_writeback`, `mve_vector_mem_operand`, `neon_vector_mem_operand`, `mve_struct_mem_operand`, `neon_struct_mem_operand`, `neon_vcmla_lane_prepare_operands`, `arm_eliminable_register`, `coproc_secondary_reload_class`, `symbol_mentioned_p`, `label_mentioned_p`, `tls_mentioned_p`, and `arm_cannot_copy_insn_p`.
- Multi-register memory APIs include `adjacent_mem_locations`, `ldm_stm_operation_p`, `load_multiple_operation`, `store_multiple_operation`, `multi_register_push`, `load_multiple_sequence`, `store_multiple_sequence`, `arm_gen_load_multiple`, `arm_gen_store_multiple`, `gen_ldm_seq`, `gen_stm_seq`, and `gen_const_stm_seq`.
- Block copy APIs include `arm_gen_cpymemqi`, `gen_cpymem_ldrd_strd`, and helpers for unaligned straight/loop copying.
- Compare/reload/ABI APIs include `arm_decompose_di_binop`, `arm_select_dominance_cc_mode`, `arm_select_cc_mode`, `arm_gen_compare_reg`, `arm_gen_return_addr_mask`, `arm_reload_in_hi`, `arm_reload_out_hi`, `arm_must_pass_in_stack`, `arm_function_arg_padding`, `arm_pad_reg_upward`, `offset_ok_for_ldrd_strd`, `operands_ok_ldrd_strd`, and the opening part of `gen_operands_ldrd_strd`.

## Control Flow

The initial partial block finishes a PIC address legalization path by recursively legitimizing base and offset pieces, forcing illegal constant offsets into registers, and handling wide integer/soft-float modes with an emitted `addsi3` when a raw `PLUS` address would not be safe.

PIC setup is split by ABI and ISA mode. `arm_load_pic_register` exits early when no PIC offset table is needed, a single PIC base is used, or FDPIC is active. VxWorks RTP uses named GOT base/index symbols. The generic path creates a synthetic PIC label number, builds an UNSPEC-based PC-relative GOT offset, then emits either a unified ARM/Thumb-2 load or Thumb-1 sequences that may need `thumb_find_work_register` when the PIC register is high. The helper always emits `emit_use(pic_reg)` to protect the PIC register against life analysis around nonlocal control flow.

FDPIC static address generation first tries to classify a symbol as text/read-only or data using `arm_is_segment_info_known`. Unknown nonfunction FDPIC symbols use GOT relocation pessimistically. Known functions and writable objects use GOTOFF plus the FDPIC register. Non-FDPIC, non-symbol, or read-only cases use a PC-relative label/offset sequence.

Address legitimacy dispatches by ISA mode. ARM state accepts base registers, supported auto-increment/decrement forms, post/pre-modify by a legal index, minipool labels after reload, selected constant-pool symbols, and register-plus-index forms. Thumb-2 has similar structure but tighter auto-modify and offset ranges, MVE vector special cases, and no register post-modify except through the dedicated MVE predicate. Thumb-1 uses low-register/SP/frame/arg-pointer restrictions, rejects certain pre-reload subword frame/arg references, and has limited positive offsets by mode size.

TLS legalization branches by `SYMBOL_REF_TLS_MODEL`. Global-dynamic and local-dynamic models either use GNU2 descriptor sequences plus `arm_load_tp` or construct libcall blocks to `__tls_get_addr`. Initial-exec emits a GOT/TLS load sequence and then adds the thread pointer. Local-exec forms a TLS LE constant and adds it to the thread pointer. FDPIC variants add the FDPIC register and restore it around soft thread-pointer calls.

`arm_legitimize_address` handles TLS first, delegates to Thumb-1 when appropriate, then rewrites problematic `PLUS`, `MINUS`, and absolute constant addresses before re-running PIC legalization on the original expression. `thumb_legitimize_address` focuses on out-of-range constant offsets and register ordering, then also re-runs PIC legalization.

Cost computation routes Thumb-1 to separate speed/size estimators and otherwise enters a large `arm_rtx_costs_internal` switch. It models SET, MEM, PARALLEL load/store multiple, arithmetic, division/libcalls, comparisons, extensions, constants, SIMD constants, FP conversions, FMA, calls, and asm operands. Cost paths depend heavily on `current_tune->insn_extra_cost`, `current_tune->addr_mode_costs`, target feature flags, and whether the caller is optimizing for speed or size.

Scheduler hooks apply CPU-specific tweaks before generic dependency handling. Cortex-A7 reorders ready lists to place older-only dual-issue instructions before younger-capable ones. XScale, Cortex-A9, and FA726TE adjust dependency costs for shifted operands, FP MAC dependencies, CPSR dependencies, and branch/call/load-after-store heuristics.

SIMD immediate recognition converts constants to byte patterns and classifies them into NEON/MVE immediate encodings, with special handling for FP vectors, MVE 128-bit restrictions, and big-endian duplicate-only vectors. Vector initialization first tries direct VMOV/VDUP/constant-pool forms, then splats, patches a single varying lane, or falls back to stack construction.

The load/store-multiple peephole path first recognizes candidate sequences by extracting base registers, offsets, volatility, register ordering, SP/base hazards, and target-specific profitability. Generation either builds a `PARALLEL` LDM/STM with optional writeback or emits scalar moves when profitability says not to use multiple transfer. Public peephole expanders reorder memory/register operands as needed and emit setup adds for out-of-range base offsets.

Block copy expansion handles small constant copies only. Aligned copies use LDM/STM-sized groups and byte/halfword tail stores. Unaligned copies choose straight-line or looped unaligned load/store sequences depending on size optimization and length, using interleaving to hide latency. `gen_cpymem_ldrd_strd` prefers DImode LDRD/STRD-style moves when alignment and volatility allow, falling back to `arm_gen_cpymemqi` when neither source nor destination is aligned enough.

Condition-code selection maps compare expressions to specialized CC modes for floating point, swapped shifter compares, reverse subtract compares, dominance/conditional comparisons, Thumb-1 bit tests, flag-setting arithmetic, carry/borrow patterns, and DImode synthesized comparisons. `arm_gen_compare_reg` emits either a DImode compare sequence or a direct compare into `CC_REGNUM`, with special RSB-mode scratch handling.

Reload-time halfword helpers synthesize HImode loads/stores as byte operations when direct HImode register moves or memory forms are unavailable. They resolve spilled pseudo stack slots, split complex addresses into legal base-plus-small-offset forms, avoid scratch/output overlap, and handle byte order when combining or splitting two bytes.

The final ABI helpers decide stack passing and register/stack padding for AAPCS vs legacy APCS, especially big-endian small aggregates, complex, fixed-point, and integral values. LDRD/STRD validation then starts: offsets, register pair legality, alignment, immediate-offset MEM recognition, RAW/WAW load hazards, and constant-store register repair are checked before the function continues beyond this chunk.

## State and Data Dependencies

- Global/target state: `flag_pic`, `pic_labelno`, `crtl->uses_pic_offset_table`, `cfun->machine->pic_reg`, `arm_pic_register`, `arm_stack_protector_guard_offset`, `TARGET_*` feature predicates, `arm_disable_literal_pool`, `arm_ld_sched`, `arm_tune`, `arm_tune_xscale`, `fix_cm3_ldrd`, `unaligned_access`, `optimize`, and `optimize_size`.
- GCC RTL state: many paths emit instructions directly with `emit_insn`, `emit_move_insn`, `emit_set_insn`, `emit_jump_insn`, `emit_libcall_block`, and sequence delimiters. Address and copy helpers mutate or replace RTX operands passed by pointer.
- Reload/LRA state: address predicates and reload helpers depend on `reload_in_progress`, `reload_completed`, `lra_in_progress`, `reg_renumber`, `reg_equiv_mem`, `reg_equiv_address`, and `find_replacement`.
- Dataflow state: Thumb prologue/epilogue scratch discovery reads `df_get_live_out`/`df_get_live_in` for entry/exit blocks.
- Tuning tables: cost and scheduler decisions rely on `current_tune->insn_extra_cost`, `addr_mode_costs`, `vec_costs`, `sched_adjust_cost`, and generated instruction attributes such as `get_attr_type`, `get_attr_shift`, and `get_attr_conds`.
- ABI/type state: FDPIC segment classification and argument padding query trees, declarations, section attributes, `decl_readonly_section`, `compute_reloc_for_constant`, `int_size_in_bytes`, and type predicates.
- Endianness state: SIMD boolean packing, byte-tail copies, reload halfword synthesis, return-in-MSB behavior, and AAPCS padding all branch on `BYTES_BIG_ENDIAN`.

## Dependencies

This chunk depends on GCC middle-end and backend APIs for RTL construction, machine modes, tree/declaration inspection, libcall expansion, reload metadata, instruction recognition, scheduler attributes, vector constants, and target hooks. It also depends on ARM machine-description-generated functions and predicates such as `gen_pic_load_addr_unified`, `gen_addsi3`, `gen_load_tp_hard`, `gen_tlscall`, `gen_unaligned_loadsi`, `gen_cbranchsi4`, `gen_movhi`, `gen_rsb_imm_compare_scratch`, `load_multiple_operation`, `store_multiple_operation`, and many CC/UNSPEC constants defined elsewhere.

The code is tightly coupled to ARM, Thumb-1, Thumb-2, VFP, NEON, MVE, TLS, FDPIC, VxWorks RTP, AAPCS/APCS, and CPU tuning feature macros. Many helpers are referenced by `.md` patterns and target hook tables outside this chunk, so their observable API includes exact operand mutation and boolean rejection behavior, not just return values.

## Risks and Edge Cases

- The chunk starts and ends mid-feature: the beginning of `legitimize_pic_address` and the end of `gen_operands_ldrd_strd` are not visible here, so assumptions about their full invariants require adjacent chunks.
- PIC/FDPIC code relies on synthetic label numbers and UNSPEC forms that must remain consistent with machine-description splitters and assembler output; copying or reordering these incorrectly can produce invalid PC-relative relocations.
- Address predicates are phase-sensitive. The same RTX can be accepted or rejected depending on reload/LRA state, strictness, MVE/NEON mode, literal-pool settings, and whether frame/arg/virtual registers have been eliminated.
- Several decisions intentionally reject otherwise plausible forms to avoid reload failures, unpredictable ARM architectural behavior, Cortex-M3 LDRD errata, interrupted LDM stack corruption, or Thumb-1 high-register constraints.
- Cost modeling contains many approximate constants and CPU-specific heuristics. Changes can affect instruction selection, scheduling, vectorization profitability, and code size in nonlocal ways.
- SIMD immediate recognition has explicit limitations: big-endian non-duplicate vectors are rejected, MVE requires 128-bit vector constants, and one path asserts 64-bit `HOST_WIDE_INT` for immediate class 17.
- Block copy and LDRD/STRD expansion assume small constant lengths and carefully track alignment, volatility, and byte order. Incorrect MEM offsets or automodify offsets could silently generate wrong copies.
- Reload halfword helpers are scratch-register fragile. They rely on DImode scratch allocation conventions and careful overlap checks; changes here risk clobbering the value being loaded/stored or the address base.
- ABI padding behavior differs subtly between AAPCS and legacy APCS, and between big- and little-endian targets; small aggregate and fixed/complex types are special cases.

## Unresolved Cross-Chunk References

- The chunk begins at line 8267 inside the previous `legitimize_pic_address` implementation. Earlier handling for the `orig` address forms, parameters such as `pic_reg` and `compute_now`, and calls into `arm_pic_static_addr` are outside this chunk.
- Prologue save-mask computation that guarantees `thumb_find_work_register` has a usable pushed register is referenced but not visible.
- Target hook registration for the functions in this chunk is outside the range, so exact hook table wiring must be verified in other chunks.
- Machine-description patterns and generated `gen_*` functions used throughout this chunk are not defined here; their operand constraints are essential to validate emitted RTL.
- The full implementations of `load_multiple_operation`, `store_multiple_operation`, `multi_register_push`, and some adjacent multi-register recognizers are partly obscured by the range size and should be reconciled with neighboring chunks when merging.
- `gen_operands_ldrd_strd` continues past line 17275; the final repair paths for illegal ARM register pairs, any final operand mutation, and its return conditions are unresolved here.
