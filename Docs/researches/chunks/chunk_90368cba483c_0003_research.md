# Chunk Research: chunk_90368cba483c_0003

Source path: `sources/gcc/gcc/config/i386/i386.cc`
Line range: 18591-27569

## Scope

This chunk covers a large middle section of the GCC i386/x86 backend implementation.  It includes target hooks and helper APIs for data and stack alignment, nested-function static chains and trampolines, machine-dependent builtin folding, vector math library ABI selection, AVX/AVX-512 shuffle/scatter helpers, reload/register-class policy, hard-register mode legality, RTL and vectorizer cost models, profiling and thunk assembly output, machine reorganization padding passes, type/mode support hooks, inline asm adjustment, stack protector and EH data formatting, OpenMP/OpenACC SIMD clone sizing, atomic floating environment expansion, local binding/relocation policy, and the start of memory-address base/offset extraction.

## API Surface

- Alignment hooks: `ix86_data_alignment`, `ix86_lower_local_decl_alignment`, `ix86_local_alignment`, and `ix86_minimum_alignment` adjust object, local, and dynamic-realignment requirements using ABI compatibility, cache-line preference, IAMCU psABI, x86-64 array alignment rules, vector/scalar modes, user alignment, atomics, and preferred stack boundary state.
- Nested-function and trampoline support: `ix86_static_chain`, `ix86_trampoline_init`, `ix86_allocate_stack_slots_for_args`, and `ix86_warn_func_return` select static-chain storage, synthesize executable trampoline bytes including optional CET ENDBR instructions, suppress argument slots and return warnings for naked functions, and may request executable stack support.
- Builtin folding APIs: `ix86_vector_shift_count`, `ix86_masked_all_ones`, `ix86_fold_builtin`, and `ix86_gimple_fold_builtin` fold CPU builtins, scalar bit-manipulation builtins, vector shifts, min/max, comparisons, blend, abs, shuffle, and selected BMI/LZCNT/TZCNT cases either to constants or to more generic GIMPLE expressions.
- Vector library hooks: `ix86_veclibabi_svml`, `ix86_veclibabi_acml`, and `ix86_veclibabi_aocl` construct external vector math function declarations for recognized combined math functions, vector widths, precisions, ABIs, and unsafe-math conditions.
- Vectorization support: `ix86_vectorize_builtin_scatter`, `use_rsqrt_p`, `ix86_default_vector_cost`, `ix86_builtin_vectorization_cost`, `ix86_preferred_simd_mode`, `ix86_autovectorize_vector_modes`, `ix86_get_mask_mode`, and the `ix86_vector_costs` class provide scatter builtin selection, reciprocal-square-root eligibility, default vector costs, preferred vector modes, mask modes, and loop/vectorizer profitability policy.
- Permutation and ternlog helpers: `avx_vpermilp_parallel`, `avx_vperm2f128_parallel`, `vpternlog_redundant_operand_mask`, and `substitute_vpternlog_operands` validate RTL parallel permutations and remove false dependencies for redundant VPTERNLOG operands.
- Register allocation and reload hooks: `ix86_register_priority`, `ix86_preferred_reload_class`, `ix86_preferred_output_reload_class`, `ix86_secondary_reload`, `ix86_class_likely_spilled_p`, `ix86_callee_save_cost`, `ix86_hardreg_mov_ok`, `ix86_secondary_memory_needed`, `ix86_secondary_memory_needed_mode`, `ix86_class_max_nregs`, `ix86_can_change_mode_class`, `ix86_memory_move_cost`, `ix86_register_move_cost`, `ix86_hard_regno_nregs`, `ix86_regmode_natural_size`, `ix86_hard_regno_mode_ok`, `ix86_hard_regno_call_part_clobbered`, `ix86_modes_tieable_p`, and `ix86_spill_class` encode detailed x86 register-file constraints and movement costs.
- Cost-model helpers: `ix86_set_reg_reg_cost`, `ix86_vec_cost`, `ix86_widen_mult_cost`, `ix86_multiplication_cost`, `ix86_division_cost`, `ix86_shift_rotate_cost`, `ix86_insn_cost`, `vec_fp_conversion_cost`, `unspec_pcmp_p`, and `ix86_rtx_costs` estimate operation costs from processor cost tables, ISA availability, mode width, vector splitting, and RTL shape.
- Output and reorg hooks: `machopic_output_stub`, `x86_order_regs_for_local_alloc`, `ix86_ms_bitfield_layout_p`, `x86_this_parameter`, `x86_can_output_mi_thunk`, `x86_output_mi_thunk`, `x86_file_start`, `x86_field_alignment`, `x86_function_profiler`, `ix86_min_insn_size`, `ix86_avoid_jump_mispredicts`, `ix86_pad_returns`, `ix86_pad_short_function`, `ix86_seh_fixup_eh_fallthru`, `ix86_split_stlf_stall_load`, and `ix86_reorg` emit target-specific assembly or mutate late RTL layout.
- Type, ABI, and language hooks: `ix86_invalid_conversion`, `ix86_invalid_unary_op`, `ix86_invalid_binary_op`, `ix86_scalar_mode_supported_p`, `ix86_libgcc_floating_mode_supported_p`, `ix86_vector_mode_supported_p`, `ix86_c_mode_for_suffix`, `ix86_md_asm_adjust`, `ix86_encode_section_info`, `ix86_reverse_condition`, `output_387_reg_move`, `i386_solaris_elf_named_section`, `ix86_mangle_type`, `ix86_emit_support_tinfos`, `ix86_fn_abi_va_list`, `ix86_canonical_va_list_type`, and `ix86_enum_va_list` integrate x86 modes, asm constraints, name mangling, section flags, x87 moves, and ABI-specific `va_list` types.
- Runtime and ABI support: `ix86_stack_protect_guard`, `ix86_stack_protect_guard_symbol_p`, `ix86_stack_protect_runtime_enabled_p`, `ix86_stack_protect_fail`, `asm_preferred_eh_data_format`, `ix86_memmodel_check`, `ix86_simd_clone_compute_vecsize_and_simdlen`, `ix86_simd_clone_usable`, `ix86_loop_unroll_adjust`, `ix86_float_exceptions_rounding_supported_p`, `ix86_atomic_assign_expand_fenv`, `ix86_binds_local_p`, `ix86_reloc_rw_mask`, `symbolic_base_address_p`, `base_address_p`, and the partial `extract_base_offset_in_addr` implement target policy for stack guards, EH pointer encodings, memory model validation, SIMD clones, unrolling, floating exception state, binding, relocations, and address decomposition.

## Control Flow

The alignment functions are mostly straight-line filters over target flags and type/mode predicates.  They first preserve ABI-required or historical minimums, then selectively raise or lower alignment based on storage class, object size, vector/float modes, x86-64 array rules, and whether optimization-oriented alignment is allowed.

Trampoline generation branches early on 64-bit versus 32-bit code.  The 64-bit path emits optional ENDBR64, materializes the function address into `r11`, materializes the static chain into `r10`, and jumps through `r11`.  The 32-bit path chooses a register load or stack push for the static chain, emits optional ENDBR32, emits a relative jump, and compensates for stack-chain and ENDBR entry offsets when calculating displacement.

Builtin folding is organized as large `switch` statements on `enum ix86_builtins`.  Constant folding returns `tree` constants or vector constants when all operands are suitable.  GIMPLE folding rewrites calls in-place using `gsi_replace`, `gsi_insert_before`, `gimple_build_assign`, and `gimple_build` only when ISA checks, operand shape, masks, and side-effect constraints make the generic form legal and profitable.

Register-class and mode hooks use predicate layers: broad class checks first, then x86-specific register-file constraints, then target-feature exceptions such as SSE2/SSE4.1, AVX512VL/BW/DQ, mask registers, x87 stack registers, MMX, REX/REX2/EVEX register encodings, inter-unit move costs, and LRA/reload state.  Many functions return `NO_REGS`, a narrower class, or a secondary-memory decision to guide reload and allocation.

The cost model recursively classifies RTL or vectorizer statements.  `ix86_rtx_costs` handles special cheap forms first, then falls through by RTL code to assign a base cost and either stop recursion or allow subexpression scanning.  `ix86_vector_costs::add_stmt_cost` derives mode/type information from `vectype`, scalar statement info, or GIMPLE assignment/call shape, adds x86-specific costs, records register pressure, gathers/scatters, reductions, cross-lane permutations, and adjusts final costs by frequency and target quirks.

Late machine reorganization recomputes instruction-to-basic-block mappings, applies SEH EH-fallthrough NOP fixups, optionally splits STLF-prone vector loads, pads short functions or returns, and applies AMD K8 jump-window padding when enabled.  These passes operate directly on RTL instruction streams with CFG-derived exit edges and instruction-length estimates.

## State And Side Effects

- Global target/tuning state is read heavily: `TARGET_*` feature macros, `ix86_tune_cost`, `ix86_cost`, `ix86_tune`, `ix86_cmodel`, `ix86_preferred_stack_boundary`, `ix86_align_data_type`, `flag_pic`, `flag_cf_protection`, `flag_unsafe_math_optimizations`, profiling flags, vectorizer params, and target hooks.
- Function-local compiler state is mutated in several places: `ix86_static_chain` may set `ix86_static_chain_on_stack`; trampoline and thunk generation emits RTL instructions; `ix86_expand_avx_vzeroupper` initializes `function_abis[ABI_VZEROUPPER]` and emits a fake call; `x86_output_mi_thunk` temporarily changes `flag_force_indirect_call` and `pic_offset_table_rtx`; `ix86_reorg` rewrites RTL.
- Persistent/static state appears in `current_machopic_label_num` for Mach-O stubs and `ix86_tls_stack_chk_guard_decl` for cached TLS stack guard declarations.  `x86_field_alignment` uses a static `warned` flag to issue the GCC 11 atomic-field psABI note only once.
- Assembly output functions write directly to `FILE *` streams or `asm_out_file` and switch sections.  Profiling and Mach-O stub generation have externally visible assembler effects.
- `ix86_md_asm_adjust` rewrites inline asm outputs/constraints, emits a sequence for flag outputs, and adds a flags clobber when no flag output is present.  `map_egpr_constraints` allocates replacement constraint strings with `xstrdup`.
- `ix86_vector_costs` maintains per-cost-location counters for GPR/SSE pressure, AVX256 permutations, reduction kinds, and unroll preference, then changes accumulated vectorizer costs in `finish_cost`.

## Dependencies

This chunk depends on GCC middle-end data structures (`tree`, `gimple`, `gimple_stmt_iterator`, `cgraph_node`, vectorizer `vec_info`, `stmt_vec_info`, `slp_tree`, loop metadata), RTL (`rtx`, `rtx_insn`, machine modes, register classes, optabs, recog attributes), target option macros and cost tables, builtins and combined functions, and assembler/object-format conditionals such as Mach-O, PE-COFF, Solaris ELF, and executable-stack support.

It also calls many helpers defined elsewhere in the x86 backend or GCC core, including `iamcu_alignment`, `ix86_function_regparm`, `ix86_get_callcvt`, `ix86_check_builtin_isa_match`, `fold_builtin_cpu`, `get_ix86_builtin`, `ix86_emit_binop`, `ix86_legitimate_address_p`, `output_set_got`, `legitimize_pic_address`, `ix86_init_large_pic_reg`, `default_*` target hooks, vectorizer query helpers, cost adjustment helpers, and numerous machine-description generators such as `gen_avx_vzeroupper_callee_abi`, `gen_nops`, `gen_simple_return_internal_long`, and SSE load patterns.

## Risks And Edge Cases

- Alignment code is ABI-sensitive.  Small changes can silently break old GCC compatibility, x86-64 array alignment guarantees, IAMCU psABI behavior, or dynamic stack realignment decisions for 32-bit `long long` and atomics.
- Trampoline bytes are hand-encoded.  Incorrect offsets, ENDBR skipping, pointer-mode selection, or static-chain location handling can produce invalid executable trampolines or nested-function ABI breakage.
- Builtin folding must preserve side effects, NaN/exception behavior, mask semantics, immediate validity, and ISA availability.  Several folds intentionally bail out unless masks are all ones or fallback vectors are constant and side-effect free.
- Register and reload hooks are tightly coupled to machine descriptions and reload/LRA assumptions.  Misclassifying a mode/register-class pair can lead to impossible reloads, invalid encodings, partial-register stalls, or poor allocation choices.
- Cost functions contain many target-specific heuristics and comments marking approximations.  Changes can alter vectorization, if-conversion, unrolling, reassociation, and instruction selection profitability across CPUs.
- Late reorg functions mutate RTL after most analysis.  Incorrect instruction-size estimates or misplaced padding/NOP insertion can affect unwind correctness, branch prediction mitigation, and debug-location adjacency.
- Inline asm constraint rewriting for APX EGPR must preserve special constraints, braced register names, flag outputs, and old source compatibility.  Constraint string expansion is manual and easy to desynchronize from constraint definitions.
- SIMD clone sizing rejects unsupported types and large `simdlen` values based on register-passing heuristics.  It is sensitive to public/private linkage, explicit user annotations, and current ISA features.
- Floating environment expansion combines x87 and SSE state.  It relies on target builtins and compound expressions to hold, clear, restore, and re-raise exceptions in the correct order.

## Unresolved Cross-Chunk References

- The chunk begins immediately inside the broader alignment section; preceding definitions and hook table registration for these functions are outside this line range.
- `ix86_fold_builtin`, `ix86_gimple_fold_builtin`, `ix86_rtx_costs`, and `ix86_vector_costs::add_stmt_cost` are long switch-heavy functions whose case sets depend on builtin enumerations, machine modes, unspec codes, and MD patterns defined outside this chunk.
- `x86_output_mi_thunk` relies on calling-convention helpers, PIC setup helpers, and thunk hook registration outside this range.
- The report range ends in the middle of `extract_base_offset_in_addr`; the continuation and callers that consume the extracted `base`, `symbase`, and `offset` values are in the next chunk.
- Target hook macro assignments and the final `TARGET_*` initialization table that bind many of these static functions to GCC's backend interface are not visible in this chunk.
