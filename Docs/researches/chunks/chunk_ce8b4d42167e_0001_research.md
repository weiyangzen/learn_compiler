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
