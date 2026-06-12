# Research: sources/gcc/gcc/config/riscv/riscv.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ce8b4d42167e_0001: lines 1-8769
- chunk_4b8fda05b0e2_0002: lines 8770-16520

## Synthesized Findings

### chunk_ce8b4d42167e_0001 lines 1-8769

# Chunk Research: chunk_ce8b4d42167e_0001

Source path: `sources/gcc/gcc/config/riscv/riscv.cc`
Line range: 1-8769

## Scope

This chunk covers the opening half of GCC's RISC-V target implementation. It defines core per-function machine state, target tuning tables, attribute tables, constant and address handling, move expansion, RTL costs, conditional branch and conditional-move expansion, argument and return-value ABI classification, vector calling-convention validation, operand printing, section selection, and the first frame-save predicates. The chunk ends inside the frame/prologue support area, at the opening of `riscv_save_reg_p`; full frame layout and prologue/epilogue generation continue in later chunks.

## APIs And Entry Points

Externally visible or target-hook-facing functions in this chunk include:

- `riscv_frame_info::reset`: clears cached frame layout fields.
- `riscv_zilsd_valid_mem_p`: validates aligned 2*XLEN Zilsd memory accesses.
- `riscv_parse_tune`: resolves `-mtune` or CPU tune names through `riscv-cores.def`.
- Constant and symbol APIs: `riscv_float_const_rtx_index_for_fli`, `riscv_symbolic_constant_p`, `riscv_split_symbol_type`, `riscv_const_insns`, `riscv_split_const_insns`, `riscv_split_symbol`.
- Address and move APIs: `riscv_regno_mode_ok_for_base_p`, `riscv_index_reg_class`, `riscv_regno_ok_for_index_p`, `riscv_valid_base_register_p`, `riscv_address_insns`, `riscv_load_store_insns`, `riscv_emit_move`, `riscv_emit_unary`, `riscv_emit_binary`, `riscv_unspec_address`, `riscv_legitimize_address`, `riscv_move_integer`, `riscv_legitimize_poly_move`, `riscv_legitimize_move`, `riscv_split_doubleword_move`, `riscv_split_sum_of_two_s12`.
- Comparison and conditional APIs: `riscv_expand_int_scc`, `riscv_expand_float_scc`, `riscv_expand_conditional_branch`, `canonicalize_comparands`, `riscv_target_conditional_move`, `riscv_expand_conditional_move`.
- ABI APIs: `riscv_init_cumulative_args`, `riscv_function_arg`, `riscv_function_arg_advance`, `riscv_arg_partial_bytes`, `riscv_function_value`, `riscv_libcall_value`, `riscv_pass_by_reference`, `riscv_return_in_memory`, `riscv_setup_incoming_varargs`, `riscv_insn_callee_abi`, `get_riscv_cc`.
- Attribute/type APIs: handlers for `naked`, `interrupt`, `riscv_vector_cc`, `riscv_vls_cc`, and `riscv_rvv_vector_bits`; helpers for vector type validation and function ABI selection.
- Assembly/section APIs: `riscv_union_memmodels`, `riscv_get_v_regno_alignment`, `riscv_asm_output_opcode`, `riscv_output_move`, `riscv_output_return`, `riscv_print_operand`, `riscv_print_operand_address`, `riscv_in_small_data_p`, `riscv_select_section`, `riscv_unique_section`, `riscv_use_blocks_for_constant_p`, `riscv_elf_select_rtx_section`.
- Frame-related helpers starting here: `riscv_set_frame_expr`, `riscv_frame_set`, `riscv_far_jump_used_p`, `riscv_save_return_addr_reg_p`; `riscv_save_reg_p` begins but its body is mostly outside this chunk.

Most static functions in this region are not direct hooks yet, but many are later bound to GCC target hooks near the file end: legitimate constants and addresses, move/cost hooks, argument hooks, ABI hooks, operand printing, section selection, and varargs handling.

## State And Data

The chunk defines three major state structures:

- `riscv_frame_info` stores total frame size, GPR/FPR/vector save masks, save-libcall and multi-push metadata, save-area offsets, frame-pointer offsets, and argument-pointer offsets.
- `mode_switching_info` stores dynamic/static floating-point rounding-mode state (`dynamic_frm`, `static_frm_p`, `cfun_call`).
- `machine_function` stores RISC-V per-function state: varargs save size, `naked` and interrupt flags, interrupt privilege mode, attribute-check flag, far-jump flag, frame info, separate shrink-wrap bookkeeping, and FRM mode switching info.

Important globals and tables:

- `riscv_slow_unaligned_access_p`, `riscv_vector_unaligned_access_p`, `riscv_user_wants_strict_align`, `riscv_stack_boundary`, `riscv_vector_chunks`, `riscv_bytes_per_vector_chunk`, `riscv_registering_builtins`.
- `tune_param` and `riscv_microarchitecture` select scheduling, instruction cost, alignment, unaligned access, divmod expansion, vector cost, macro-fusion, and preferred-agnostic behavior.
- `riscv_regno_to_class` maps hard registers to GCC register classes.
- Multiple `riscv_tune_param` constants describe generic, Rocket, SiFive, T-HEAD, XiangShan, generic OOO, Tenstorrent, MIPS P8700, Andes, SpacemiT, and Synopsys cost models.
- Attribute specification arrays register GNU and `[[riscv::...]]` spellings for function, type, vector, VLS calling convention, norelax, interrupt, and naked attributes.
- `gpr_save_reg_order` and `zcmp_save_reg_order` provide save/restore order metadata used by later prologue/epilogue code.
- FLI tables (`fli_value_hf`, `fli_value_sf`, `fli_value_df`, `fli_value_print`) encode the 32 Zfa `fli` immediate values for half, single, and double precision.

## Control Flow And Behavior

### Constants, Symbols, And Addresses

Integer constant synthesis is centered on `riscv_build_integer_1` and `riscv_build_integer`. The recursive search first handles direct `addi`/`lui` and single-bit `bseti`, then explores final `addi`, `xori`, shifts, rotates, bit clears, Zba `shNadd` forms, close adjusted immediates, Zbs bit setting, inverted constants, split high/low 32-bit construction, Zbkb `pack`, and pseudo-assisted multi-register sequences. `riscv_move_integer` consumes the chosen operation list and emits RTL, including temporary saving for sequences that need both halves.

Symbol classification flows through `riscv_tls_symbol_p`, `riscv_symbol_binds_local_p`, `riscv_classify_symbol`, `riscv_classify_symbolic_expression`, and `riscv_symbolic_constant_p`. The result distinguishes TLS, absolute, PC-relative, GOT, TLS LE/TLSDESC, and force-to-memory forms. `riscv_split_symbol` emits high/low sequences for absolute and PC-relative symbols when explicit relocations allow it; PC-relative splitting creates local `.LA%u` labels and emits `auipc`.

Address legality begins in `riscv_classify_address`, with a first chance for T-HEAD-specific address classification. Base-register, base-plus-offset, `LO_SUM`, and small constant addresses are accepted subject to mode rules. RVV modes reject most offsets and `LO_SUM`; a zero address for vector load/store is accepted as a special optimization. `riscv_legitimize_address` handles TLS addresses, split symbols, base-plus-offset materialization, scaled stack addressing for shift-add forms, and `shorten_memrefs` compressed-load/store offset shaping.

TLS address generation branches by TLS model. GD/LD either use TLSDESC or call `__tls_get_addr`; IE loads from GOT and adds `tp`; LE emits `%tprel_hi/%tprel_lo` through `riscv_tls_add_tp_le`.

### Moves And Poly-Int Values

`riscv_legitimize_move` is the main move expander. It handles `CONST_POLY_INT` values via `riscv_legitimize_poly_move`, including dynamic `vlenb`-based arithmetic and vector-required diagnostics. It special-cases vector-to-scalar subregs using RVV extract operations, subword memory loads with implicit extension, non-register destinations, half/BF NaN-boxing into FPRs, constants that need pool/symbol/TLS handling, Zilsd even-register-pair constraints, and invalid memory addresses that need forced address registers.

`riscv_split_64bit_move_p`, `riscv_expand_zilsd_misaligned_move`, and `riscv_split_doubleword_move` decide when RV32 64-bit moves or RV64 128-bit moves must be split. They account for Zilsd alignment and even/odd GPR pairs, Zfa FLI constants, FPR moves, RV32 double moves through Zfa or XTheadFmv, and overlap-safe low/high move ordering.

`riscv_output_move` maps selected RTL moves to assembly templates for GPR/FPR/memory/constants/FLI/poly-int `vlenb` reads. It delegates T-HEAD moves first and returns `#` for moves that must be split later.

### Costing And If-Conversion

`riscv_const_insns`, `riscv_address_insns`, `riscv_load_store_insns`, `riscv_rtx_costs`, `riscv_address_cost`, and `riscv_insn_cost` estimate instruction costs for constants, addresses, memory operations, arithmetic, bit manipulation, floating point, vector constants, comparisons, branches, divides, extensions, byte swaps, and unspec AUIPC. These costs depend heavily on `tune_param`, target extensions (`Zba`, `Zbb`, `Zbs`, `Zbkb`, `Zfa`, `Zicond`, `XThead*`, `XAndesPerf`, `Ztso`), mode size, and whether new pseudos may be created.

If-conversion support replaces generic thresholds with RISC-V branch costs in `riscv_max_noce_ifcvt_seq_cost` and adjusts profitability for redundant zero/sign extensions, promoted-subreg moves, and GPR zero moves in `riscv_noce_conversion_profitable_p`.

### Comparisons And Conditional Moves

Integer comparison expansion canonicalizes immediates and sub-XLEN operands. `riscv_emit_int_compare` rewrites equality against large constants into subtract-against-zero when cheap, adjusts magnitude comparisons when adjacent constants are cheaper, extends operands to `word_mode`, and forces registers. `riscv_emit_int_order_test` may invert comparisons or force RHS registers to match RISC-V compare instruction forms.

Floating comparisons in `riscv_emit_float_compare` lower ordered/unordered cases into combinations of equality tests or quiet compare patterns and rewrites NE via EQ plus inversion when useful. Branch expansion uses these canonical forms and emits `gen_condjump`.

`riscv_expand_conditional_move` supports several strategies: target conditional-move extensions (`XMIPSCMOV`, `SFB_ALU`, `XTheadCondMov`), Zicond-like `IF_THEN_ELSE`, or a generic mask sequence using `scc`, `neg`, `and`, `not`, and `ior`. It also has several specialized Zicond patterns for `0/reg/imm` combinations and unsigned power-of-two boundary comparisons rewritten as shifts against zero.

### ABI And Calling Convention

Argument classification is centralized in `riscv_get_arg_info`. It first tries named-argument special cases: flattened FP aggregates in one or two FPRs, scalar/complex FP values in FPRs, one-FP-plus-one-GPR aggregates, scalable vector arguments in vector registers, VLS calling-convention vector-register passing, and VLS aggregate-in-GPR passing. It then falls back to stack/GPR partitioning, including even-register alignment for doubleword varargs.

Aggregate flattening recursively traverses records, arrays, unions, complex types, scalar floats, integers, and VLS vector types. It has psABI compatibility warnings for GCC 10 zero-width bit-field behavior and GCC 16 empty-union/zero-length-array behavior. The VLS path allows up to eight fields and uses ABI_VLEN limits.

Vector ABI support tracks mask registers, vector register groups, LMUL alignment, tuple modes, VLS container modes, VLS ABI_VLEN variants from 32 through 16384, and callee-saved vector registers for the vector calling convention. `riscv_fntype_abi_1` selects the standard vector ABI if return or argument types are RVV types or a vector CC attribute is present; it selects a VLS ABI when `riscv_vls_cc`/`vls_cc` is present; otherwise it uses the default ABI.

Return values reuse the same argument classifier after promotion. Pass-by-reference rejects values that can be passed in FPR/vector registers, forces anonymous scalable vector arguments by reference, and otherwise uses the 2*XLEN size rule. Varargs setup saves remaining GPR argument registers into the pretend argument area and records `cfun->machine->varargs_size`.

### Attributes, Assembly Printing, Sections, And Early Frame Logic

Attribute handlers validate function-only `naked`, type-level `interrupt` privilege strings, `rnmi` extension requirements, VLS ABI_VLEN values, and `riscv_rvv_vector_bits` usage. Vector type validation checks V extension availability, ELEN integer/float support, minimum VLEN, and XTheadVector limitations for fractional LMUL.

`riscv_print_operand` implements RISC-V operand modifiers for relocations, branch conditions, memory-model suffixes, non-temporal hints, vector operand variants, vector constants, LMUL/policy strings, bit indices, register numbers, adjacent registers, zero register printing, and FLI literal spelling. `riscv_print_operand_address` emits base+offset, `LO_SUM`, constant-int-as-x0, and symbolic addresses.

Small-data and section helpers route small objects and constants to `.sdata`, `.sbss`, and `.srodata` variants unless the large code model disables small-data anchoring or forces per-function literal pools. `riscv_set_frame_expr`, `riscv_frame_set`, `riscv_far_jump_used_p`, and `riscv_save_return_addr_reg_p` begin frame/prologue support: they attach CFI notes, create frame-related stores, conservatively mark far jumps by estimating function size before reload, and decide when the incoming return address must be saved.

## Dependencies

This chunk depends on GCC core RTL, tree, target hook, register allocation, reload, emit, optab, cost, varasm, diagnostic, function ABI, vectorizer, and section APIs. It also depends on generated or local RISC-V headers and pattern generators:

- `riscv-v.h`, `riscv-vector-costs.h`, `riscv-subset.h`, `riscv-cores.def`, and `riscv-vector-switch.def`.
- Machine description-generated functions and predicates such as `gen_auipcdi`, `gen_tlsdesc`, `gen_got_load_tls_*`, `gen_tls_add_tp_*`, `gen_condjump`, `gen_riscv_xpack_di_si_2`, `gen_movdfsisi3_rv32`, `gen_movsidf2_*`, `gen_th_*`, `satisfies_constraint_*`, `valid_vec_immediate_p`, and many target flags.
- T-HEAD extension hooks such as `th_classify_address`, `th_output_move`, `th_asm_output_opcode`, and `th_print_operand_address`.
- RVV helper namespace `riscv_vector`, including builtin type checks, vector mode lookup, tuple subpart modes, element extraction, NF, and LMUL mode mapping.
- Global compiler state such as `cfun`, `crtl`, `current_pass`, `current_function_decl`, `reload_in_progress`, `reload_completed`, `flag_pic`, `targetm`, `function_abis`, `default_function_abi`, `g_switch_value`, and register liveness arrays.

## Risks And Edge Cases

- Constant synthesis is highly extension-sensitive. Small changes in `riscv_build_integer` can alter pattern recognition, costs, pseudo creation, and emitted RTL in reload-sensitive contexts.
- Several functions intentionally pass `allow_new_pseudos=false` when used from pattern conditions. Accidentally permitting pseudos there can make recognition and cost decisions inconsistent across compiler phases.
- RVV address legality is stricter than scalar legality. Allowing offsets, `LO_SUM`, or vector subregs in addresses can produce invalid RVV load/store patterns.
- `CONST_POLY_INT` handling assumes RVV availability for nonconstant vector-length values and uses scalar arithmetic sequences derived from `vlenb`; incorrect divisor or multiplier logic can break frame offsets and vector-size calculations.
- ABI flattening has historical compatibility behavior and warnings. Changes can silently alter psABI passing/return rules for C/C++ aggregates, zero-width bit-fields, empty unions, zero-length arrays, VLS vectors, and mixed FP/GPR structs.
- Vector calling convention state uses `used_vrs`, mask register counts, LMUL alignment, and VLS ABI_VLEN. Incorrect accounting can overlap argument registers or select an ABI incompatible with call-insn metadata.
- `riscv_print_operand` must stay synchronized with `riscv.md` operand modifiers. Adding or changing a modifier in one place only can produce bad assembly or operand lossage.
- Memory model suffix generation has special Ztso behavior for AMO/LR/SC. Misclassification could overconstrain or underconstrain atomic operations.
- The chunk begins frame save logic but not full prologue/epilogue generation. `riscv_save_return_addr_reg_p` depends on later frame computation and liveness decisions, especially far-jump handling before reload.

## Unresolved Cross-Chunk References

- Full frame layout, save/restore masks, interrupt prologues, shrink-wrapping, Zcmp push/pop, and epilogue generation continue after line 8769.
- The target hook macro table binding these functions to GCC hooks is outside this chunk near the end of the file.
- Builtin registration and expansion referenced by headers and target hooks are outside this chunk.
- Scheduler hooks, register move costs, hard-register mode validity, mode switching, vectorization hooks, sanitizer/memtag hooks, function multiversioning, shadow stack, and final target initializer are outside this chunk.
- Many generated instruction emitters and constraints referenced here are defined in RISC-V `.md` files or generated GCC headers, not in this source chunk.


### chunk_4b8fda05b0e2_0002 lines 8770-16520

# Chunk Research: chunk_4b8fda05b0e2_0002

Source path: `sources/gcc/gcc/config/riscv/riscv.cc`  
Line range: 8770-16520

## Scope Summary

This chunk covers the main RISC-V backend target hook implementation from the tail of register-save selection through the final `targetm` initializer. It includes frame layout computation, prologue and epilogue expansion, shrink wrapping, scheduler hooks, assembly file/function emission, option override and per-function target switching, register and mode legality hooks, vectorization hooks, mode-switching hooks for VXRM/FRM, function multiversioning dispatch generation, hardware address sanitizer tagging support, CRC expansion, constant-operation synthesis, and the hook macro bindings.

The chunk begins inside the tail of `riscv_save_reg_p`, so the initial save-register predicates are partly outside this line range. It ends after `struct gcc_target targetm = TARGET_INITIALIZER;` and the generated-header include.

## APIs And Hook Implementations

- Frame and unwind support:
  - `riscv_avoid_multi_push`, `riscv_use_multi_push`, `riscv_avoid_save_libcall`, `riscv_use_save_libcall`
  - `riscv_compute_frame_info`, `riscv_initial_elimination_offset`, `riscv_return_addr`, `riscv_set_return_address`
  - `riscv_save_reg`, `riscv_restore_reg`, `riscv_for_each_saved_reg`, `riscv_for_each_saved_v_reg`
  - `riscv_expand_prologue`, `riscv_expand_epilogue`, `riscv_epilogue_uses`, `riscv_can_use_return_insn`
  - shrink-wrap hooks: `riscv_get_separate_components`, `riscv_components_for_bb`, `riscv_process_components`, prologue/epilogue component emitters, and handled-component marking.
- Zcmp, save/restore, and stack-clash helpers:
  - `riscv_save_libcall_count`, `riscv_multi_push_*_count`, `riscv_adjust_*_cfi_*`, `riscv_gen_multi_push_pop_insn`, `riscv_gen_multi_pop_insn`
  - `riscv_first_stack_step`, `riscv_allocate_and_probe_stack_space`, `riscv_allocate_and_probe_stack_loop`, `riscv_v_adjust_scalable_frame`
  - `riscv_gen_gpr_save_insn`, `riscv_gpr_save_operation_p`, `riscv_zcmp_valid_stack_adj_bytes_p`
- Register, mode, and cost hooks:
  - `riscv_secondary_memory_needed`, `riscv_register_move_cost`, `riscv_hard_regno_nregs`, `riscv_hard_regno_mode_ok`, `riscv_modes_tieable_p`, `riscv_class_max_nregs`
  - `riscv_memory_move_cost`, `riscv_slow_unaligned_access`, `riscv_can_change_mode_class`, `riscv_constant_alignment`, `riscv_promote_function_mode`
  - `riscv_function_value_regno_p`, `riscv_get_raw_result_mode`, `riscv_bitint_type_info`, `riscv_c_mode_for_floating_type`
- Scheduling hooks:
  - `riscv_issue_rate`, `riscv_sched_init`, `riscv_sched_variable_issue`, `riscv_sched_reorder`, `riscv_sched_adjust_cost`, `riscv_sched_can_speculate_insn`
  - vector configuration cache state is held in the file-scope `last_vconfig`.
- Assembly and object emission:
  - `riscv_emit_attribute`, `riscv_declare_function_name`, `riscv_declare_function_size`, `riscv_asm_output_alias`, `riscv_asm_output_external`, `riscv_file_start`, `riscv_file_end`, `riscv_output_mi_thunk`
  - emits `.attribute`, `.variant_cc`, `.option arch`, `.option norelax`, GNU property notes for Zicfilp/Zicfiss, and RTL-generated C++ thunks.
- Option and function-attribute handling:
  - `riscv_override_options_internal`, `riscv_option_override`, `riscv_save_restore_target_globals`, `riscv_option_restore`, `riscv_option_save`, `riscv_option_print`
  - `riscv_set_current_function`, `riscv_merge_decl_attributes`, `riscv_function_ok_for_sibcall`, `riscv_get_interrupt_type`
- Vector and scalar language hooks:
  - vector mode support, mask mode, alignment, misalignment, array mode, preferred SIMD mode, related mode, permutation expansion, zero-call-used-regs, vectorization cost creation, and preferred else values.
  - scalar support for HFmode/BFmode, float evaluation method, `_FloatN`, libgcc floating-mode support, and libfunc initialization for HF/BF arithmetic and comparisons.
- Mode switching:
  - `riscv_emit_mode_set`, `riscv_mode_needed`, `riscv_mode_after`, `riscv_mode_entry`, `riscv_mode_exit`, and `riscv_mode_priority`
  - entity-specific helpers for VXRM and FRM, including dynamic FRM backup/restoration around calls.
- Function multiversioning:
  - `parse_features_for_version`, `compare_fmv_features`, `riscv_same_function_versions`, `riscv_compare_version_priority`, `riscv_check_target_clone_version`, `riscv_mangle_decl_assembler_name`
  - dispatcher/resolver generation via `add_condition_to_bb`, `dispatch_function_versions`, `make_resolver_func`, `riscv_generate_version_dispatcher_body`, `riscv_get_function_versions_dispatcher`.
- Expanders and utilities:
  - saturation arithmetic/truncation expanders: `riscv_expand_usadd`, `riscv_expand_ssadd`, `riscv_expand_ussub`, `riscv_expand_sssub`, `riscv_expand_usmul`, `riscv_expand_ustrunc`, `riscv_expand_sstrunc`
  - CRC expanders: `expand_crc_using_clmul`, `expand_reversed_crc_using_clmul`
  - constant operation synthesis: `synthesize_ior_xor`, `synthesize_and`, `synthesize_add`, `synthesize_add_extended`
  - CFI/shadow-stack predicates: `is_zicfiss_p`, `is_zicfilp_p`, `need_shadow_stack_push_pop_p`
  - prefetch and hardware address sanitizer hooks: `riscv_prefetch_cookie`, `riscv_prefetch_offset_address_p`, `riscv_can_tag_addresses`, `riscv_memtag_tag_bitsize`.

## Control Flow

Frame layout is computed by `riscv_compute_frame_info`. It first mirrors mid-end outgoing-argument sizing, determines whether interrupt handlers need a temporary register saved, resets `cfun->machine->frame`, builds GPR/FPR/vector save masks, decides whether save/restore libcalls or Zcmp multi-push can cover the GPR save area, accounts for interrupt CSR save space, then lays out outgoing arguments, locals, vector saves, FPR saves, GPR saves, varargs, pretend args, and final total frame size. The layout order is consumed later by elimination offsets and prologue/epilogue expansion.

Prologue expansion prefers Zcmp multi-push over save/restore libcalls, then handles T-Head interrupt pushes, ordinary GPR/FPR saves, frame-pointer setup, vector-register saves, scalable vector frame adjustment, and constant stack allocation with optional stack-clash probing. The code temporarily clears `frame->mask` or adjusts `frame->fmask` while parts of the save set are handled by multi-push or libcalls, then restores the original masks before leaving.

Epilogue expansion reverses the prologue with several return styles: normal return, sibcall return, and exception return. It handles dynamic stack allocations through the hard frame pointer, computes `step1`, `step2`, libcall size, and multi-pop size, restores vector/FPR/GPR saves, handles T-Head interrupt pop accounting, emits final stack adjustments with CFA notes, optionally uses Zcmp `popret` or save/restore restore-return libcalls, applies EH stack adjustment, checks shadow-stack return addresses, and finally emits normal, sibcall, or interrupt returns.

Shrink wrapping is intentionally conservative. It refuses separate wrapping when save/restore libcalls, interrupt handlers, or nonconstant GPR offsets are present. It only exposes saved GPR/FPR components whose stack offsets are small immediate operands and never separately wraps hard FP or RA.

Scheduler control flow records a simple last vector configuration in `riscv_sched_variable_issue` when an issued instruction has static AVL/vtype data. `riscv_sched_reorder` currently returns immediately before the ready-queue swap logic, so the compatibility scan below that early return is dead in this chunk. Cost adjustment only applies to vector code under selected microarchitectures, and LMUL latency scaling is gated by `TARGET_ADJUST_LMUL_COST`.

Option override first enforces ISA/ABI relationships, then derives tuning, alignment, vector chunk size, stack-protector guard settings, stack-clash parameters, and default GCC target-option nodes. Per-function target switching restores function-specific options, reinitializes machine modes, and swaps saved target globals only when the current declaration changes.

Function multiversioning builds feature masks by temporarily restoring default target options, parsing a version string, and restoring the previous options. Dispatchers are sorted by priority, mask length, popcount, and bit order, then each resolver basic block tests whether required feature bits are absent from the inverted runtime feature mask. The generated resolver calls `__init_riscv_feature_bits` directly because IFUNC resolvers run before constructors.

The final section is macro binding rather than executable control flow: it assigns the functions defined in this and earlier chunks to GCC target hooks, then instantiates `targetm`.

## State And Side Effects

- `cfun->machine->frame` is the central mutable frame-layout state. Fields touched here include `mask`, `fmask`, `vmask`, `save_libcall_adjustment`, `multi_push_adj_base`, `multi_push_adj_addi`, `frame_pointer_offset`, `hard_frame_pointer_offset`, `arg_pointer_offset`, `gp_sp_offset`, `fp_sp_offset`, `v_sp_offset_top`, `v_sp_offset_bottom`, and `total_size`.
- `cfun->machine` function-local flags are read and mutated for naked functions, interrupt handlers, interrupt mode, attribute checking, dynamic FRM state, call-state tracking, static-FRM tracking, and separately shrink-wrapped registers.
- Global and target-option state is intentionally mutated during option override and target-version parsing: `target_flags`, `global_options`, `global_options_set`, `target_option_default_node`, `target_option_current_node`, `tune_param`, `riscv_microarchitecture`, `riscv_vector_chunks`, `riscv_bytes_per_vector_chunk`, `riscv_slow_unaligned_access_p`, `riscv_vector_unaligned_access_p`, `riscv_stack_boundary`, and stack-protector guard globals.
- Assembly emission writes directly to `asm_out_file`; file-end emission may switch to `.note.gnu.property`.
- Prologue/epilogue routines emit RTL instructions, frame notes, CFA notes, stack probes, barriers, shadow-stack push/pop/checks, and interrupt returns.
- Trampoline initialization writes generated instruction words and data into the trampoline memory object and emits a clear-cache call.
- Function multiversioning creates and mutates GIMPLE CFGs, temporary variables, resolver decls, ifunc aliases, cgraph nodes, and symbol names.
- Vector zero-call-used-regs may emit vsetvl and vector moves; it reports a hard `sorry` if it cannot find a GPR to hold VL.

## Dependencies

This chunk depends on RISC-V backend definitions and helpers outside the range, including register-number constants, masks, ABI helpers, target predicates, vector helpers, tuning tables, instruction generators from machine descriptions, and many macros such as `TARGET_ZCMP`, `TARGET_SAVE_RESTORE`, `TARGET_VECTOR`, `TARGET_ZICFISS`, `GP_REG_FIRST`, `V_REG_FIRST`, `UNITS_PER_WORD`, `UNITS_PER_V_REG`, `RISCV_PROLOGUE_TEMP`, `MULTI_PUSH_GPR_MASK`, and `ZCMP_*`.

GCC middle-end and RTL dependencies include `cfun`, `crtl`, `df_regs_ever_live_p`, `function_abi_aggregator`, `rtx`, `rtx_insn`, `emit_insn`, `emit_jump_insn`, `gen_rtx_*`, `REG_NOTES`, `RTX_FRAME_RELATED_P`, `poly_int64`, `sbitmap`, `basic_block`, `edge`, GIMPLE builders, cgraph APIs, target-option save/restore APIs, and target hook declarations.

External codegen dependencies include the generated instruction patterns and predicates referenced by names such as `gen_add3_insn`, `gen_sub3_insn`, `gen_gpr_restore`, `gen_riscv_mret`, `gen_sspush`, `gen_sspopchk`, `code_for_gpr_multi_push_*`, `code_for_pred_*`, `gen_riscv_clmul_*`, and T-Head helper functions such as `th_int_get_mask`, `th_mempair_*`, and `th_int_adjust_cfi_prologue`.

Vector-specific behavior depends heavily on the `riscv_vector` namespace for mode classification, tuple/subpart handling, vsetvl emission, costing, masks, permutation expansion, feature verification, and function-specific vector code generation.

Function multiversioning depends on feature-bit parsing and runtime support outside this chunk: `riscv_process_target_version_str`, `riscv_minimal_hwprobe_feature_bits`, `get_target_version`, `RISCV_FEATURE_BITS_LENGTH`, `__riscv_feature_bits`, and `__init_riscv_feature_bits`.

## Risks And Edge Cases

- The chunk starts inside `riscv_save_reg_p`, so the complete predicate for deciding saved registers must be reconstructed with the previous chunk. This matters because all frame masks depend on that predicate.
- Prologue and epilogue temporarily mutate `frame->mask` and `frame->fmask`. Any early exit or future insertion in those regions must restore the masks correctly or later unwinding/restoration logic can diverge from the computed frame layout.
- Zcmp multi-push has special handling for the invalid `{s0-s10}` grouping by widening to `{s0-s11}`. Mask/count changes here affect stack size, CFI, and FPR placement in reserved space.
- Interrupt handlers have extra save rules and CSR/FCSR save paths. These paths share `RISCV_PROLOGUE_TEMP_REGNUM` with large-frame and CSR handling, so register liveness and mask accounting are fragile.
- Stack-clash probing emits barriers to preserve page-probe invariants. Removing or reordering those barriers can create asynchronous-signal unsafe stack gaps.
- Vector save/restore adjusts the stack one vector register at a time and may use scalable `poly_int64` sizes. Several paths require `to_constant()` after earlier checks; wrong assumptions about scalable values can ICE.
- `riscv_sched_reorder` contains unreachable queue-reordering code after an unconditional `return riscv_issue_rate ();`. If this is intentional, the comments overstate active behavior; if not, vector vsetvl reduction is disabled.
- `riscv_set_current_function` uses `new_tree` after deriving it from function-specific target state. The early-return and default-node cases rely on earlier option machinery guaranteeing a non-null target option when restoration is needed.
- Trampoline generation hand-encodes instructions and has separate Zicfilp and endian paths. Any change in trampoline sizes or offsets must keep `TRAMPOLINE_CODE_SIZE`, pointer fields, and cache flushing synchronized.
- Function multiversioning's `add_condition_to_bb` tests `(runtime_mask_complement & required_features) == 0` over all feature-bit words. The inverted mask convention is non-obvious and must match `dispatch_function_versions`.
- Saturating arithmetic expanders rely on Xmode extension, bit tricks, and precise signedness. Comment names for some functions mention the wrong standard-name family (`ssadd`/`usadd` where the function implements sub), so the implementation should be trusted over those comments.
- Hardware address tagging is enabled only for RV64 plus a pointer-masking extension, with a fixed libsanitizer tag size of 8 bits. Runtime/ABI support is assumed elsewhere.
- Constant-operation synthesis compares against estimated constant-load budgets. Targets with new bitmanip or rotate costs may need retuning to avoid pessimal expansion.

## Unresolved Cross-Chunk References

- The beginning of `riscv_save_reg_p` and earlier target helpers, address handling, ABI argument/return handling, builtin setup, cost functions, macro-fusion predicates, and many constants are defined before line 8770.
- The target hook table binds many functions not visible in this chunk, including `riscv_legitimize_address`, `riscv_rtx_costs`, `riscv_address_cost`, `riscv_insn_cost`, `riscv_va_start`, `riscv_return_in_memory`, argument-passing hooks, builtin hooks, section-selection hooks, and warning/attribute tables.
- Generated instruction functions and recognizer attributes used here come from `.md` files and generated headers, not from this source chunk.
- T-Head interrupt and mempair helpers are used but not defined here; their exact mask semantics and CFI layout must be checked in adjacent/backend files.
- The runtime shape of `__riscv_feature_bits` and the implementation of `__init_riscv_feature_bits` are external to this source file, so multiversion dispatch correctness depends on another runtime component.
- The final include `gt-riscv.h` supplies generated GTY/GC metadata and is outside the line range.

