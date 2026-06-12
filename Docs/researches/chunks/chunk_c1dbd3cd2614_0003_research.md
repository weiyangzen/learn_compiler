# Chunk Research: chunk_c1dbd3cd2614_0003

Source path: `sources/gcc/gcc/config/mips/mips.cc`  
Line range: 16531-23696

## Scope

This chunk covers the later half of the MIPS backend implementation. It starts inside the MIPS SIMD Architecture builtin descriptor table, then implements builtin type/declaration/expansion hooks, MIPS16 inline constant pools, R10000 cache-barrier reorganization, PIC call annotation, instruction hazard and machine reorg passes, C++ thunk emission, compression-mode switching, target option override and register usage setup, microMIPS helpers, trampoline/profiler/PCH/vector helpers, MSA vector expansion, target ABI/class hooks, and finally the `targetm` hook table initialization.

## APIs And Hook Implementations

- `mips_init_builtins`, `mips_builtin_decl`, `mips_builtin_vectorized_function`, and `mips_expand_builtin` implement the target builtin lifecycle. They register available entries from `mips_builtins`, cache declarations in `mips_builtin_decls`, map instruction codes through `mips_get_builtin_decl_index`, expose target builtin declarations, vectorize scalar `sqrt`/`sqrtf` to MSA `fsqrt`, and expand calls through type-specific dispatch.
- `mips_expand_builtin_insn` is the central builtin RTL adapter. It rewrites operands for Loongson immediates, MSA immediate vectors, fill/insert/interleave/shuffle patterns, fused multiply-add operand order, dot-product in/out operands, and branch/test forms before calling `maybe_expand_insn`.
- `mips_expand_builtin_compare_1`, `mips_expand_builtin_direct`, `mips_expand_builtin_movtf`, `mips_expand_builtin_msa_test_branch`, `mips_builtin_branch_and_move`, `mips_expand_builtin_compare`, and `mips_expand_builtin_bposge` build comparison, conditional move, MSA test-branch, and DSP position comparison RTL sequences.
- MIPS16 constant-pool APIs are `mips16_add_constant`, `mips16_emit_constants_1`, `mips16_emit_constants`, `mips16_insn_length`, `mips16_rewrite_pool_constant`, `mips16_rewrite_pool_refs`, and `mips16_lay_out_constants`.
- R10K speculation protection is implemented by `r10k_simplify_address`, `r10k_uncached_address_p`, `r10k_safe_address_p`, `r10k_safe_mem_expr_p`, `r10k_needs_protection_p_1`, `r10k_needs_protection_p_store`, `r10k_needs_protection_p_call`, `r10k_needs_protection_p`, `r10k_protected_bb_p`, and `r10k_insert_cache_barriers`.
- PIC call relaxation helpers are `mips_call_expr_from_insn`, `mips_pic_call_symbol_from_set`, `mips_find_pic_call_symbol`, `mips_annotate_pic_call_expr`, public `mips_get_pic_call_symbol`, and `mips_annotate_pic_calls`.
- Pipeline simulation helpers are `mips_sim_reset`, `mips_sim_init`, `mips_sim_next_cycle`, `mips_sim_wait_reg`, `mips_sim_wait_regs_1`, `mips_sim_wait_regs`, `mips_sim_wait_units`, `mips_sim_wait_insn`, `mips_sim_record_set`, `mips_sim_issue_insn`, `mips_sim_issue_nop`, `mips_sim_finish_insn`, and `mips_seq_time`.
- Late RTL reorg APIs include `mips_set_fast_mult_zero_zero_p`, `mips_set_tuning_info`, `mips_expand_to_rtl_hook`, `vr4130_avoid_branch_rt_conflict`, `vr4130_align_insns`, `mips_reorg_process_insns`, `mips_expand_ghost_gp_insns`, `mips_df_reorg`, `mips16_split_long_branches`, `mips_insert_insn_pseudos`, `mips_reorg`, `mips_machine_reorg2`, and pass factory `make_pass_mips_machine_reorg2`.
- `mips_output_mi_thunk` implements `TARGET_ASM_OUTPUT_MI_THUNK` by generating RTL for `this` adjustment, optional vcall offset load, direct sibcall or indirect jump, then running final assembly output for the thunk.
- `mips_set_compression_mode` and `mips_set_current_function` switch between base, MIPS16, and microMIPS target globals and mode flags on a per-function basis.
- `mips_option_override`, `mips_conditional_register_usage`, `mips_eh_uses`, `mips_epilogue_uses`, `mips_final_prescan_insn`, and `mips_final_postscan_insn` implement major target option validation/defaulting, register availability, EH/epilogue liveness, and final assembler scan behavior.
- microMIPS and MIPS pattern helpers include `mips_mulsidi3_gen_fn`, `umips_save_restore_pattern_p`, `umips_output_save_restore`, `mips_load_store_bonding_p`, `umips_load_store_pair_p`, `umips_output_load_store_pair`, `umips_movep_target_p`, `mips_trampoline_code_size`, `mips_trampoline_init`, `mips_function_profiler`, `mips_shift_truncation_mask`, and `mips_prepare_pch_save`.
- Vector and MSA helper APIs include `mips_vectorize_vec_perm_const`, `mips_expand_msa_reduc`, `mips_sched_reassociation_width`, `mips_expand_vec_unpack`, `mips_msa_vec_parallel_const_half`, `mips_msa_shf_i8`, `mips_expand_vi_broadcast`, `mips_gen_const_int_vector`, `mips_gen_const_int_vector_shuffle`, `mips_expand_vector_init`, `mips_expand_vec_reduc`, `mips_expand_vec_minmax`, `mips_expand_msa_cmp`, `mips_expand_vec_cmp_expr`, and `mips_expand_vec_cond_expr`.
- Final target hooks in this chunk include case threshold, floating environment atomic expansion, spill/allocation class adjustment, promotion, noop truncation, constant alignment, ASan shadow offset, starting frame offset, file end, long-double mode selection, bit-clear detection, patchable entry no-op, and the `struct gcc_target targetm = TARGET_INITIALIZER` hook table.

## Control Flow

Builtin control starts from `TARGET_INIT_BUILTINS`, which walks `mips_builtins` and registers only entries whose availability predicate returns nonzero. Later, `TARGET_EXPAND_BUILTIN` decodes the machine function code, rejects unsupported MIPS16 uses, dispatches by `mips_builtin_type`, prepares operands from `CALL_EXPR_ARG`, performs MIPS-specific operand normalization, and finally emits the matching `.md` pattern.

MIPS16 constant layout runs late over the RTL stream. It optionally splits instructions, scans each useful insn for pool references, rewrites constant-pool addresses to local labels, tracks instruction addresses and maximum reachable pool address, inserts an explicit jump-around barrier if no natural barrier appears in time, emits sorted/aligned constants at a barrier, and emits a final pool at function end.

The R10K barrier path is CFG and DF driven. It builds def-use chains, simplifies addresses through single definitions and notes, classifies stack/static/uncached memory as safe, scans blocks in reverse postorder, tracks whether predecessor regions are protected, and inserts `gen_r10k_cache_barrier` before the first unsafe access in an unprotected region. Calls reset protection because callees need not protect return paths.

PIC call annotation also depends on DF chains. It finds indirect `CALL` RTX expressions, traces the register holding the call address back through symbol loads, `%call16` unspecs, notes, or one simple copy, requires all reaching definitions to agree, then stores the symbol in an `UNSPEC_CALL_ATTR` wrapped around the call's args-size operand.

Machine reorg is split across two passes. `mips_reorg` handles MIPS16 pool layout and optional DF-based PIC/R10K work before delay-slot scheduling. `mips_machine_reorg2` then processes hazards, optional VR4130 alignment, ghost GP expansion for long branches, MIPS16 long-branch splitting, and `.insn` pseudo insertion.

`mips_reorg_process_insns` forces final splitting, recalculates branch lengths, records all `LO_SUM` uses, then walks instructions again to delete or nop orphaned high-part relocations, break delay-slot sequences when compact-branch forbidden-slot or P6600 branch-prediction hazards benefit, insert hazard nops for HILO/load/forbidden-slot cases, and update `cfun->machine->all_noreorder_p`.

Option override control is a long validation/defaulting sequence. It normalizes compression state, architecture/tune/ISA/ABI/register-size/FPU options, feature dependencies such as MSA, DSP, Loongson, paired-single, PIC/abicalls, branch-likely, explicit relocations, and errata flags, then initializes operand punctuation, DWARF register mappings, hard-register mode caches, machine status allocator, and target globals.

Vector permutation control first canonicalizes one-vector versus two-vector selectors, then tries generic `vec_select`/`vec_concat`, swapped operands, Loongson even/odd, Loongson `pshufh`, Loongson byte broadcast, and MSA shuffle forms. In test mode it emits into a temporary sequence with raw virtual registers and discards the sequence after recognition.

## State And Data

- `mips_builtins` is a static descriptor table whose visible portion in this chunk contains many MSA operations and MIPSr6 scalar FP builtins. Entries encode name, availability, builtin kind, function type, instruction code, purity, and optional condition.
- `mips_builtin_decls` and `mips_get_builtin_decl_index` are GTY roots used by builtin registration, vectorization, and FENV expansion.
- `mips16_constant` and `mips16_constant_pool` are transient pool-list structures allocated with `XNEW` and released after constant emission.
- R10K analysis reads `cfun->machine->frame`, DF use-def chains, dominance info, block predecessor edges, MEM metadata, and target option `mips_r10k_cache_barrier`.
- PIC call annotation mutates existing call RTL by replacing an args-size operand with an `UNSPEC_CALL_ATTR`; later `mips_get_pic_call_symbol` reverses that encoding for output patterns.
- `mips_sim` stores DFA state, issue rate, current cycle, remaining issue slots, and last setter/time for each hard register. It temporarily writes global scheduler `curr_state` and uses global `mips_sim_insn`.
- Reorg mutates RTL instruction chains heavily: splitting, adding nops/barriers/labels/jumps, deleting insns, moving delay-slot sequence members, changing patterns to `gen_nop`, and changing function machine flags.
- `old_compression_mode`, `mips16_globals`, `micromips_globals`, `mips_base_*` flags, `target_flags`, and selected `targetm` fields hold compression-mode and option-derived target state.
- `mips_hard_regno_mode_ok_p`, `mips_dwarf_regno`, `fixed_regs`, `call_used_regs`, and register-class bitsets are initialized or modified in option/register-usage hooks.
- Vector helpers use fixed maximum selector length `MAX_VECT_LEN == 16`, temporary RTL sequences, forced vector registers, const vectors, endian-dependent element numbering, and MSA/Loongson feature predicates.

## Dependencies

This chunk depends on earlier definitions of enums, macros, target flags, builtin descriptor macros, builtin availability predicates, CPU tables, ABI constants, register numbers/classes, MIPS symbol classification, call/address emitters, cost/scheduler helpers, prologue/frame helpers, and target hook helpers. It also depends on generated instruction pattern functions and `CODE_FOR_*` IDs from MIPS `.md` files.

Important GCC middle-end/back-end dependencies include `tree` builtin APIs, RTL constructors and recognizers, `expand_operand`, `maybe_expand_insn`, `emit_*` routines, dataflow (`df_*`), dominance, CFG block/edge iteration, scheduler DFA APIs, `final`, assembler output hooks, register allocation hooks, vectorizer hooks, sanitizer and atomic FENV hooks, and GTY garbage collection.

The chunk includes `gt-mips.h` after defining `targetm`, so GC metadata generation for GTY-marked globals and types is a cross-file/generated dependency.

## Risks And Edge Cases

- Builtin expansion is sensitive to descriptor-table order, generated instruction codes, operand counts, and immediate ranges. A mismatched MSA builtin signature can trigger ICEs via `gcc_assert`, emit wrong operand order, or degrade diagnostics to generic "invalid argument" errors.
- Several MSA immediate paths only range-check when the operand is already `CONST_INT_P`; nonconstant invalid arguments are left to `maybe_expand_insn`, so diagnostics depend on recognizer behavior.
- `mips_expand_builtin_insn` reports `error_opno` with 1-based wording that is manually assigned per transformed operand. The insert/insve cases set `error_opno = 2` while checking the index held in `ops[3]`, making the message semantics dependent on builtin argument ordering.
- MIPS16 pool layout approximates PC-relative reachability and padding. Incorrect instruction length estimates, missing barriers, or unexpected section partitioning can place pools out of range; the code explicitly disables some partitioning in MIPS16 mode elsewhere in this chunk.
- R10K safety proof is conservative and depends on DF precision, dominance, MEM_EXPR/MEM_OFFSET quality, and symbolic offset checks. False negatives add barriers; false positives would be speculation-safety bugs.
- PIC call annotation relies on args-size `UNSPEC` overloading. Any pattern that assumes the original args-size operand before calling `mips_get_pic_call_symbol` would misinterpret call attributes.
- Late reorg mutates instruction streams after scheduling. Breaking `SEQUENCE`s, deleting high relocations, and inserting nops can invalidate assumptions from earlier passes; the code compensates by rescanning and reprocessing newly introduced insns.
- `mips_break_sequence` removes a `SEQUENCE` and re-adds member insns directly. Correctness depends on those insns being safe to detach and on labels/barriers/debug notes around the sequence not needing special handling.
- `mips_option_override` has many interacting feature constraints. New ISA or ABI flags must be threaded through this function, compression-mode restore logic, register usage, and hook availability consistently.
- Trampoline generation emits raw instruction words and rearranges the last two instructions for compact-branch targets. It depends on exact instruction encodings, pointer size, load-delay behavior, cache flushing, and delay-slot availability.
- Vector permutation expansion may emit trial insns and remove them on failed recognition. Missing cleanup in a new path could leave stray RTL in test mode or after failed pattern matching.
- `mips_bit_clear_info` and `mips_bit_clear_p` shift `1 << shift` through word-size loops. The current functions constrain practical use to SI/VOID modes, but widening the accepted modes without revisiting shift width would be risky.

## Unresolved Cross-Chunk References

- The start of the `mips_builtins` table, the `mips_builtin_description` structure, `mips_builtin_type`, availability functions such as MSA/MIPSr6 predicates, and `MIPS_*_FTYPE_*` enum generation are defined before this chunk.
- Most called MIPS backend helpers are outside this chunk: address classification, symbol relocation helpers, call loading, frame layout, prologue/epilogue support, scheduler cost hooks, register class predicates, vector mode support predicates, and assembler text-content helpers.
- Generated `.md` patterns such as `gen_msa_*`, `gen_loongson_*`, `gen_r10k_cache_barrier`, `gen_consttable*`, `gen_indirect_jump_and_restore`, and recognizer attributes like `get_attr_hazard`, `get_attr_compact_form`, `get_attr_length`, and `get_attr_jal` are not visible in this source chunk.
- Target option variables/macros such as `TARGET_MIPS16`, `TARGET_CB_MAYBE`, `ISA_HAS_MSA`, `TARGET_ABICALLS`, `TARGET_EXPLICIT_RELOCS`, `mips_abi`, `mips_arch_info`, and many mask constants are declared or generated elsewhere.
- The final `TARGET_*` hook mapping references many functions implemented in earlier chunks, including prologue/epilogue output, address legitimacy, argument passing, costs, scheduler hooks, TLS, section info, DWARF helpers, and register allocation hooks.
- The chunk ends with `#include "gt-mips.h"`, whose generated content and any GC root implications are outside this line range.
