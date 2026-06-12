# Chunk Research: chunk_4e43548c3dec_0002

Source path: `sources/gcc/gcc/config/rs6000/rs6000.cc`  
Line range: 8389-17397

## Scope

This chunk covers the central rs6000 backend machinery for PowerPC/RS6000 address validation and rewriting, TLS address expansion, TOC reference creation, register-use conditioning, constant and move expansion, floating-point library setup, rotate/mask instruction selection, reload and secondary reload handling, 128-bit move printing, condition-code and branch emission, assembler operand/address printing, call-template generation, function patch-area emission, float128 conversions, vector comparisons and conditional expressions, scalar conditional moves, min/max expansion, atomic load-reserve/store-conditional expanders, TOC alias sets, offload ABI options, and the beginning of constant-pool hashing.

The range starts just after `quad_load_store_p` has computed its result and ends in the middle of `rs6000_hash_constant`, so both edges need cross-chunk context.

## APIs and Entry Points

- Address predicates and builders:
  - `address_offset`, `mem_operand_gpr`, `mem_operand_ds_form`, `reg_offset_addressing_ok_p`, `virtual_stack_registers_memory_p`, `offsettable_ok_by_alignment`, `constant_pool_expr_p`, `create_TOC_reference`, `toc_relative_expr_p`, `legitimate_constant_pool_address_p`, `legitimate_small_data_p`, `rs6000_legitimate_offset_address_p`, `legitimate_indexed_address_p`, `avoiding_indexed_address_p`, `legitimate_indirect_address_p`, `macho_lo_sum_memory_operand`, `legitimate_lo_sum_address_p`, `rs6000_legitimize_address`, `rs6000_legitimate_address_p`, `rs6000_mode_dependent_address`, `rs6000_find_base_term`, and `rs6000_offsettable_memref_p`.
- TLS and debug address helpers:
  - `rs6000_output_dwarf_dtprel`, `rs6000_delegitimize_address`, `rs6000_const_not_ok_for_debug_p`, `rs6000_tls_get_addr`, `rs6000_got_sym`, `rs6000_legitimize_tls_address_aix`, `rs6000_legitimize_tls_address`, and `rs6000_init_stack_protect_guard`.
- Register and reload hooks:
  - `rs6000_conditional_register_usage`, `rs6000_secondary_memory_needed_mode`, `register_to_reg_type`, `rs6000_secondary_reload_memory`, `rs6000_secondary_reload_simple_move`, `rs6000_secondary_reload_direct_move`, `rs6000_secondary_reload_move`, `rs6000_secondary_reload`, `rs6000_secondary_reload_inner`, `rs6000_secondary_reload_gpr`, `rs6000_preferred_reload_class`, `rs6000_secondary_memory_needed`, `rs6000_secondary_reload_class`, `rs6000_can_change_mode_class`, and `rs6000_redzone_clobber`.
- Move, constant, and vector move expanders:
  - `rs6000_emit_set_const`, `can_be_rotated_to_negative_lis`, `can_be_built_by_li_lis_and_rotldi`, `can_be_built_by_li_lis_and_rldicl`, `can_be_built_by_li_lis_and_rldicr`, `can_be_built_by_li_and_rldic`, `rs6000_emit_set_long_const`, `rs6000_eliminate_indexed_memrefs`, `rs6000_emit_le_vsx_permute`, `rs6000_emit_le_vsx_load`, `rs6000_emit_le_vsx_store`, `rs6000_emit_le_vsx_move`, `valid_sf_si_move`, `rs6000_emit_move_si_sf_subreg`, `rs6000_emit_move`, `rs6000_output_move_128bit`, `rs6000_move_128bit_ok_p`, and `rs6000_split_128bit_ok_p`.
- Floating-point and compare/branch helpers:
  - `init_float128_ibm`, `init_float128_ieee`, `rs6000_init_libfuncs`, `rs6000_emit_dot_insn`, `validate_condition_mode`, `rs6000_is_valid_mask`, `rs6000_is_valid_rotate_dot_mask`, `rs6000_is_valid_and_mask`, `rs6000_insn_for_and_mask`, `rs6000_is_valid_shift_mask`, `rs6000_insn_for_shift_mask`, `rs6000_is_valid_insert_mask`, `rs6000_insn_for_insert_mask`, `rs6000_is_valid_2insn_and`, `rs6000_emit_2insn_and`, `ccr_bit`, `rs6000_reverse_condition`, `can_be_rotated_to_lowbits`, `can_be_rotated_to_positive_16bits`, `can_be_rotated_to_negative_15bits`, `rs6000_generate_compare`, `rs6000_invalid_binary_op`, `rs6000_expand_float128_convert`, `rs6000_emit_eqne`, `rs6000_emit_fp_cror`, `rs6000_emit_sCOND`, `rs6000_emit_cbranch`, `output_cbranch`, `rs6000_emit_vector_compare`, `rs6000_emit_vector_cond_expr`, `rs6000_maybe_emit_maxc_minc`, `rs6000_maybe_emit_fp_cmove`, `have_compare_and_set_mask`, `rs6000_emit_cmove`, `rs6000_emit_int_cmove`, and `rs6000_emit_minmax`.
- Assembler output and call templates:
  - `rs6000_got_register`, `rs6000_output_function_entry`, `print_operand`, `print_operand_address`, `rs6000_output_addr_const_extra`, `rs6000_assemble_integer`, `rs6000_call_template`, `rs6000_sibcall_template`, `rs6000_indirect_call_template`, `rs6000_indirect_sibcall_template`, `rs6000_pltseq_template`, `rs6000_assemble_visibility`, and `rs6000_print_patchable_function_entry`.
- Atomic expansion and miscellaneous hooks:
  - `emit_load_locked`, `emit_store_conditional`, `rs6000_pre_atomic_barrier`, `rs6000_post_atomic_barrier`, `rs6000_adjust_atomic_subword`, `rs6000_mask_atomic_subword`, `rs6000_finish_atomic_subword`, `rs6000_expand_atomic_compare_and_swap`, `rs6000_expand_atomic_exchange`, `rs6000_expand_atomic_op`, `get_TOC_alias_set`, `rs6000_abi_word_mode`, `rs6000_offload_options`, and the opening of `rs6000_hash_constant`.

Debug wrapper functions in this chunk mirror several hooks when target debug flags are active: `rs6000_debug_legitimize_address`, `rs6000_debug_legitimate_address_p`, `rs6000_debug_mode_dependent_address`, `rs6000_debug_preferred_reload_class`, `rs6000_debug_secondary_memory_needed`, `rs6000_debug_secondary_reload_class`, and `rs6000_debug_can_change_mode_class`.

## Control Flow

Address recognition is layered. Low-level helpers classify indirect, indexed, offset, `lo_sum`, TOC-relative, small-data, prefixed, vector DQ-form, and virtual-stack addresses. `rs6000_legitimate_address_p` first rejects raw ELF TLS symbols and invalid length-load/store plus forms, then accepts indirect/preinc/prefixed/quad/virtual-stack/small-data/constant-pool forms before checking offset, indexed, premodify, and `lo_sum` fallbacks. It deliberately restricts modes that can be moved through VSX or vector registers, especially `TImode`, vector D-form modes, and modes affected by `TARGET_AVOID_XFORM`.

Address rewriting in `rs6000_legitimize_address` follows those same constraints. For modes without general reg+offset support or with DQ-form restrictions, it forces pieces to registers or collapses `reg+0`. It expands non-Mach-O TLS symbol refs through the TLS helper. For large constant offsets it splits the offset into a high part emitted with `force_operand` and a low signed 16-bit part. It also creates ELF/Mach-O high/low `LO_SUM` addresses for static constants and TOC references for eligible constant-pool symbols.

TOC handling creates `UNSPEC_TOCREL` forms anchored on `TOC_REGISTER`; non-small code models may wrap the TOC reference in `HIGH`/`LO_SUM` and optionally emit a move into a provided large-TOC register. `toc_relative_expr_p` decodes plain, offset, and large-model TOC-relative expressions and stores decoded base/offset in two static pass-through globals used later by assembler printing.

TLS expansion branches by object format and TLS model. AIX/XCOFF puts TLS addresses in the TOC constant pool, uses `__tls_get_addr`-style patterns for dynamic models, and for exec models combines a loaded TOC value with the TLS pointer in GPR 13 or a 32-bit thread-pointer call. ELF local-exec, local-dynamic, global-dynamic, initial-exec, and PC-relative paths emit different generated TLS patterns, use GPR 3 as the call argument register, and temporarily store `global_tlsarg` so later call emission can output marker relocations.

Register availability is adjusted by ABI and target features. `rs6000_conditional_register_usage` fixes GPR13 on 64-bit, disables FPRs under soft-float, reserves GPR2 where TOC/pcrel policy requires it, handles ABI-specific PIC offset registers, and disables or marks AltiVec/VSX-related registers depending on feature and ABI flags.

Constant expansion first covers small integer modes directly, then constructs 64-bit constants with special cases for `li`, `lis`, `ori`, `xoris`, prefixed `pli`/`paddi`, rotate/mask combinations, repeated halves via `rldimi`, and high/low temporary-register strategies. The same routine can count instructions instead of emitting by passing `num_insns`, which makes the helper part of both expansion and cost modelling.

Move expansion is a large dispatcher. It records long-double `.gnu_attribute` state, special-cases SF/SI subregs in VSX registers, splits unaligned memory-to-memory DImode moves into two SImode moves when profitable, resolves TLS references before the ordinary move, handles Darwin 128-bit floating constants as halves, works around LRA `SDmode`/`DDmode` spill cases, forces unsuitable constants to memory, uses PC-relative or small-data default patterns, emits ELF/Mach-O high/low address materialization, creates TOC-relative constant-pool references, and validates forced constant memory before emitting the final set.

Little-endian VSX moves are emitted as paired permutes around `lxvd2x`/`stxvd2x`-style operations on older VSX targets. The code maps 128-bit scalar/vector modes to `V2DImode` or `V1TImode` where needed to keep values in vector registers and avoid GPR paths.

Rotate/mask selection is split into predicates and template emitters. The predicates prove whether constants and shifted masks can be represented by `rlwinm`, `rldicl`, `rldicr`, `rldic`, `rlwimi`, or `rldimi`; the emitters mutate extra operands into machine instruction fields and return the assembly template. `rs6000_emit_2insn_and` handles masks that need two operations, optionally expanding them into separate rotate/and/shift instructions during expand.

Secondary reload flow starts by classifying the source and destination register types. Direct/simple moves avoid memory when direct move, VSX/GPR, SPR/GPR, or same-class transfers are legal. Memory reloads consult `reg_addr[mode].addr_mask` to compute whether the selected register class can handle update, indexed, offset, DQ-form, `lo_sum`, AND -16, TOC, or symbolic addresses. If a helper is needed, `rs6000_secondary_reload` records an insn code and cost in `secondary_reload_info`; otherwise it falls back to `default_secondary_reload`. The runtime helper `rs6000_secondary_reload_inner` then rewrites unsupported memory addresses through the scratch register, emits manual updates if the class cannot use update forms, simulates AND -16, and emits the final load/store. `rs6000_secondary_reload_gpr` handles GPR misalignment/wrap reloads by materializing the address into the scratch or premodify register.

Assembler output is centralized through `print_operand` and `print_operand_address`. Operand codes print CR bit numbers, VSX register numbers, logical mnemonics, rotated shift counts, small-data relocations, vector indexed memory syntax, TOC-relative addends, TLS/PLT UNSPEC operands, function-entry dot-symbol conventions, auto-update suffixes, and subword addresses for multiword modes. `rs6000_output_addr_const_extra` completes TOC and Mach-O PIC address printing and sets `need_toc_init` when emitting explicit TOC label-relative expressions.

Call template generation formats direct, sibling, indirect, and PLT sequence calls according to ABI, PC-relative mode, secure PLT, speculation hardening, local/global dynamic TLS marker relocations, TOC save/restore needs, and Darwin long-call branch-island support. Indirect calls optionally emit `crset 2` and conditional branch forms to limit speculation unless the target policy or LR call path makes that unnecessary.

Compare and conditional control flow starts in `rs6000_generate_compare`, which chooses a CC mode, forces negative immediates out of unsigned compares, emits software IEEE 128-bit comparison calls when hardware float128 is absent, handles NaN-sensitive unordered checks, emits special XLC-compatible TFmode compare parallels, and emits V16QI vector equality tests via AltiVec. Branch and setcc helpers consume that compare result, normalize/reverse conditions as needed, and output branch hints from profile notes.

Vector conditional expressions build a vector mask from direct, swapped, or inverted comparisons, then select true/false values with bitwise `and`/`ior` composition. Scalar conditional moves prefer Power9/Power10 compare-and-set-mask, `xsmaxc`/`xsminc`, and `xxsel` opportunities; otherwise integer cmoves use `isel`, while floating cmoves reduce supported conditions to an `fsel`-compatible GE-zero test when trapping, NaN, infinity, and signed-zero semantics allow it.

Atomic expansion emits PowerPC load-reserve/store-conditional loops. Before the loop, memory addresses are forced to indirect/indexed form and release/seq-cst barriers are emitted. QI/HI operations either use native Power8 byte/halfword reservation support or widen to aligned SImode words with computed shift/mask fields. Compare-and-swap optionally loops for strong CAS, compares either directly or by XOR/OR for TImode, stores conditionally, emits failure/success labels according to failure memory order, then finishes return-value narrowing and boolean result construction. Exchange and fetch-op expansion follow the same loop/barrier/subword pattern.

The final visible lines introduce the constant-pool table design comment and begin `rs6000_hash_constant`, which recursively hashes RTL constants by code, mode, labels, wide integers, doubles, strings, expressions, ints, and wide fields. The function body continues beyond the chunk.

## State and Data

- `tocrel_base_oac` and `tocrel_offset_oac` are static pass-through globals used only to coordinate `print_operand`, `print_operand_address`, and `rs6000_output_addr_const_extra` while printing TOC-relative expressions.
- `rs6000_tls_symbol` and `rs6000_got_symbol` are GC-managed cached `rtx` symbols for `__tls_get_addr` and `_GLOBAL_OFFSET_TABLE_`.
- `global_tlsarg` is a temporary static `rtx` channel from TLS expansion into later call emission.
- `xcoff_tls_exec_model_detected` is set when 64-bit AIX exec TLS uses GPR13.
- `TOC_alias_set` is lazily initialized by `get_TOC_alias_set` and assigned to TOC-generated memory references.
- Global register arrays `fixed_regs`, `call_used_regs`, and `global_regs` are mutated by `rs6000_conditional_register_usage`.
- Target option and ABI globals drive most branches: `TARGET_TOC`, `TARGET_CMODEL`, `TARGET_PREFIXED`, `TARGET_PCREL`, `TARGET_MACHO`, `TARGET_ELF`, `TARGET_XCOFF`, `DEFAULT_ABI`, `TARGET_POWERPC64`, `TARGET_VSX`, `TARGET_ALTIVEC`, `TARGET_DIRECT_MOVE`, `TARGET_FLOAT128_HW`, `rs6000_tls_size`, `rs6000_tune`, `flag_pic`, `lra_in_progress`, `reload_completed`, and `can_create_pseudo_p()`.
- Per-mode register-address capabilities come from `reg_addr[mode]`, including address masks and reload pattern codes for GPR/FPR/VMX/VSX classes.
- Function-local machine state is touched in `rs6000_redzone_clobber` and `rs6000_print_patchable_function_entry` through `cfun->machine`.
- The atomic expanders maintain local loop labels, condition registers, widened subword temporaries, masks, shifts, and return-value temporaries.

## Dependencies

This chunk depends on GCC RTL, reload/LRA, emit, alias, tree, and assembler infrastructure: `rtx`, `rtx_insn`, `machine_mode`, `tree`, `emit_insn`, `emit_move_insn`, `emit_jump_insn`, `emit_library_call_value`, `force_reg`, `force_operand`, `force_const_mem`, `replace_equiv_address_nv`, `validize_mem`, `copy_addr_to_reg`, `gen_rtx_*`, `gen_label_rtx`, `set_unique_reg_note`, `MEM_*`, `SYMBOL_REF_*`, `CONSTANT_POOL_ADDRESS_P`, `default_secondary_reload`, `default_assemble_integer`, `default_print_patchable_function_entry`, `output_addr_const`, `output_address`, `assemble_name`, and `profile_probability`.

It also depends heavily on rs6000 machine-description generated functions and predicates, including TLS patterns, reload patterns, load/store conditional patterns, VSX/AltiVec compare/select/move patterns, direct move patterns, rotate/insert patterns, and generated branch/call attributes. Many referenced functions and macros are defined outside this chunk, such as `quad_address_p`, `quad_load_store_p`, `address_is_prefixed`, `small_data_operand`, `pcrel_local_or_external_address`, `rs6000_pcrel_p`, `rs6000_machopic_legitimize_pic_address`, `get_some_local_dynamic_name`, `easy_fp_constant`, `easy_vector_constant`, `output_vec_const_move`, `num_insns_constant`, `rs6000_slow_unaligned_access`, `FLOAT128_*` predicates, `VECTOR_*` predicates, and ABI/processor feature macros.

The libfunc setup and float128 conversion paths depend on optab/libfunc registration (`set_optab_libfunc`, `set_conv_libfunc`, `convert_optab_libfunc`, `optab_libfunc`) and on external libgcc or platform quad-float routine names such as `__gcc_qadd`, `__addkf3`, `_q_add`, and related conversion helpers.

Assembler emission depends on object-format conventions for ELF, XCOFF/AIX, Darwin/Mach-O, V4/SVR4 small data, secure PLT, PC-relative relocations, PLTSEQ relocations, and patchable function entries.

## Risks and Edge Cases

- Address validity is highly mode- and register-class-dependent. A mismatch between `rs6000_legitimate_address_p`, `rs6000_legitimize_address`, constraints, and secondary reload can produce invalid final RTL or assembler, especially for VSX/TImode, vector DQ-form, prefixed, `LO_SUM`, and TOC-relative addresses.
- The code repeatedly distinguishes "worst case" offset validation from normal address legitimacy. Incorrectly using the relaxed path for multiword GPR or 128-bit memory operations can allow offsets that cross a 16-bit boundary or violate DS/DQ alignment.
- TOC-relative printing relies on static globals set shortly before `output_addr_const` recursion. Reentrancy or unexpected nested printing would be fragile.
- AIX and ELF TLS paths have different semantics for TOC entries, TLS models, marker relocations, and thread-pointer registers. The temporary `global_tlsarg` channel must be set and cleared around library calls or later call output can miss TLS relocations.
- `rs6000_generate_compare` contains a suspicious assignment-shaped expression in the `UNEQ`/`LTGT` software float128 path: `code = (code = UNEQ) ? EQ : NE;`. This is visible in the chunk and likely merits separate review against upstream intent because it appears to assign rather than compare.
- `rs6000_secondary_reload_inner` sets `new_addr = reg` after manually emitting a `PRE_MODIFY` update. That is visible here and should be verified with the machine description because using the data register as a memory address would be surprising if not constrained by pattern shape or unreachable in practice.
- The reload logic depends on `true_regnum`, `reg_renumber`, preferred classes, and `reg_addr` tables being synchronized with target feature flags. Bad class inference can choose FPR/Altivec/GPR paths that require unavailable direct moves or scratch classes.
- SF/SI subreg handling exists because scalar SF values live in DF-format VSX slots. Bypassing `valid_sf_si_move` or the `movsi_from_sf`/`movsf_from_si` UNSPEC paths risks bit reinterpretation bugs.
- Constant synthesis uses many bit-counting and shift expressions. Several helpers guard undefined shifts explicitly, but changes around zero, all-ones, and `HOST_BITS_PER_WIDE_INT` boundaries are high risk.
- `print_operand` accepts many operand codes with strict assumptions about operand shape. Template/predicate drift can turn these into `output_operand_lossage` or malformed assembly.
- Static char buffers in call-template helpers are sized by comments and assertions. Adding relocation text or new ABI suffixes without resizing can overflow or truncate.
- Floating conditional moves deliberately avoid cases involving trapping math, NaNs, infinities, and signed zeros. Fast-math-related changes can silently alter IEEE semantics.
- Atomic subword operations widen memory to aligned SImode and intentionally drop most original MEM attributes. Alias-set preservation is limited to memory-barrier alias sets; this is necessary for correctness but sensitive to memory model and object-boundary assumptions.
- The CAS expander places the failure label before or after post barriers depending on relaxed failure memory order. Barrier placement changes can break acquire/release/seq-cst semantics.
- `rs6000_hash_constant` starts in this chunk but is incomplete, so any hash-table invariant review must continue into the next chunk.

## Unresolved Cross-Chunk References

- The chunk starts at the tail of `quad_load_store_p`; its setup, predicate cases, and relation to `quad_address_p` are defined before line 8389.
- Core address helpers referenced but not defined here include `quad_address_p`, `quad_address_offset_p`, `address_is_prefixed`, `pcrel_local_or_external_address`, `small_toc_ref`, `small_data_operand`, and several target macros/predicates initialized earlier.
- The `reg_addr` table, reload register type enums, register class maps, and processor/ABI option initialization are declared and populated before this chunk.
- Many generated `gen_*` functions and `CODE_FOR_*` values come from rs6000 machine description files outside this C++ source chunk.
- Darwin/Mach-O helpers such as `MACHO_SYMBOL_INDIRECTION_P`, `machopic_classify_symbol`, `machopic_indirection_name`, `rs6000_machopic_legitimize_pic_address`, and branch-island labeling are outside this range.
- `rs6000_call_aix` and `rs6000_call_sysv`, mentioned by the `global_tlsarg` comment, are defined after this chunk and consume the TLS call state.
- `rs6000_hash_constant` continues after line 17397, and the associated TOC hash table equality/insertion/output logic is in the following chunk.
