# Research: sources/gcc/gcc/config/sparc/sparc.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3eac6c45d244_0001: lines 1-9058
- chunk_097388b23ff7_0002: lines 9059-13991

## Synthesized Findings

### chunk_3eac6c45d244_0001 lines 1-9058

# Chunk Research: chunk_3eac6c45d244_0001

Source: `sources/gcc/gcc/config/sparc/sparc.cc`
Line range: 1-9058

## Scope

This chunk covers the opening 9058 lines of GCC's SPARC backend implementation. It establishes processor cost tables, per-function SPARC backend state, target hook bindings, option normalization, late errata workarounds, move and constant expansion, condition-code and branch expansion, TFmode helper calls, PIC/TLS/address legitimization, hard-register mode classification, frame/prologue/epilogue generation, ABI argument and return-value layout, varargs handling, vector-mode hooks, quad-float comparison libcalls, unsigned DI/FP conversion helpers, branch output templates, epilogue delay-slot validation, local allocation order, leaf-register remapping, and the beginning of doubleword split helpers.

The requested chunk ends inside the register-to-register split area: `sparc_split_reg_mem_legitimate`, `sparc_split_reg_mem`, and `sparc_split_mem_reg` are complete, while `sparc_split_reg_reg_legitimate` starts after line 9058 and continues in the next chunk.

## APIs And Hooks

The chunk binds many GCC target hooks through `TARGET_*` macros before constructing `targetm = TARGET_INITIALIZER`. Important hook implementations introduced or defined in this range include:

- Assembly and output hooks: `sparc_assemble_integer`, `sparc_asm_function_prologue`, `sparc_asm_function_epilogue`, `sparc_print_operand`, `sparc_print_operand_address`, `sparc_output_dwarf_dtprel`, `sparc_output_cfi_directive`, `sparc_dw_cfi_oprnd1_desc`, and `sparc_file_end` are declared here, though some bodies are later than this chunk.
- Scheduling and cost hooks: `sparc_adjust_cost`, `sparc_issue_rate`, `sparc_sched_init`, `sparc_use_sched_lookahead`, `sparc_rtx_costs`, and `sparc_register_move_cost` are registered; only some support routines and declarations are in this chunk.
- ABI hooks: `sparc_promote_function_mode`, `sparc_strict_argument_naming`, `sparc_pass_by_reference`, `sparc_arg_partial_bytes`, `sparc_function_arg_advance`, `sparc_function_arg`, `sparc_function_incoming_arg`, `sparc_function_arg_padding`, `sparc_function_arg_boundary`, `sparc_return_in_memory`, `sparc_struct_value_rtx`, `sparc_function_value`, `sparc_libcall_value`, `sparc_function_value_regno_p`, `sparc_builtin_saveregs`, `sparc_va_start`, and `sparc_gimplify_va_arg` are implemented in this chunk.
- Addressing hooks: `sparc_legitimate_address_p`, `sparc_legitimate_constant_p`, `sparc_legitimize_address`, `sparc_delegitimize_address`, and `sparc_mode_dependent_address_p` are implemented here, with `sparc_legitimize_reload_address` exported for the SPARC reload macro path.
- Register and mode hooks: `sparc_fixed_condition_code_regs`, `sparc_min_arithmetic_precision`, `sparc_init_modes`, `sparc_can_follow_jump`, and declarations for later hard-register hooks appear here.
- Prologue/epilogue APIs exported to MD patterns include `sparc_expand_prologue`, `sparc_flat_expand_prologue`, `sparc_expand_epilogue`, `sparc_flat_expand_epilogue`, `sparc_can_use_return_insn_p`, `output_return`, `output_sibcall`, and delay-slot predicates.
- Move/constant/branch APIs used by MD expanders include `sparc_expand_move`, `sparc_emit_set_symbolic_const64`, `select_cc_mode`, `gen_compare_reg`, `emit_scc_insn`, `emit_conditional_branch_insn`, `emit_tfmode_binop`, `emit_tfmode_unop`, `emit_tfmode_cvt`, `output_ubranch`, `output_cbranch`, `output_cbcond`, `output_v9branch`, `sparc_emit_float_lib_cmp`, `sparc_emit_floatunsdi`, and `sparc_emit_fixunsdi`.

The chunk also defines a machine-specific RTL pass, `pass_work_around_errata`, exposed through `make_pass_work_around_errata`. It runs late, after forcing instruction splitting, and inserts NOPs for selected LEON/GR/UT errata.

## State And Data Structures

The top of the file defines `struct processor_costs` and per-processor instances for Cypress, SuperSPARC, HyperSPARC, LEON variants, SPARClet, UltraSPARC variants, Niagara variants, and M8. `sparc_costs` is a global pointer selected in `sparc_option_override` based on the effective tuning CPU. The costs feed later cost and scheduling logic outside and inside this file.

`struct machine_function` stores SPARC per-function state:

- `frame_size` and `apparent_frame_size` record full frame size and the frame size excluding register-window/outgoing-argument areas.
- `frame_base_reg` and `frame_base_offset` describe the base used for saves/restores and frame references, switching between `%sp` for optimized leaf functions and `%fp` for normal functions.
- `n_global_fp_regs` records saved global/FP register count in 4-byte units.
- `leaf_function_p`, `save_local_in_regs_p`, and `prologue_data_valid_p` cache prologue decisions and enable later return-insn predicates.

Global SPARC state in this chunk includes `sparc_leaf_regs`, `sparc_indent_opcode`, `sparc_hard_reg_printed`, GOT-related GTY roots (`got_symbol_rtx`, `got_register_rtx`, `got_helper_rtx`, `got_helper_needed`), TLS symbol cache `sparc_tls_symbol`, mode classification tables (`hard_32bit_mode_classes`, `hard_64bit_mode_classes`, `sparc_mode_class`, `sparc_regno_reg_class`), and register allocation order tables for leaf versus non-leaf functions.

Several decisions rely on global compiler state: `target_flags`, `target_flags_explicit`, `sparc_cpu`, `sparc_cpu_and_features`, `sparc_code_model`, `sparc_memory_model`, `flag_pic`, `reload_in_progress`, `lra_in_progress`, `reload_completed`, `frame_pointer_needed`, `crtl`, `cfun`, `df_regs_ever_live_p`, and backend macros from SPARC headers.

## Control Flow

### Option Override And Initialization

`sparc_option_override` is the central setup routine. It parses `-mdebug-*`, applies subtarget overrides, rejects unsupported 32/64-bit configurations, forces 128-bit long double in 64-bit mode, rejects call-saved out registers, chooses default `-mcpu`/`-mtune`, applies CPU feature masks, propagates VIS feature implications, disables incompatible FPU/VIS/FsMULd combinations, enables LEON errata companion workarounds, chooses code and memory models, selects default function alignment and cache/prefetch params, disables IRA save-slot sharing by default, disables REE for 32-bit unless requested, initializes mode tables, and installs `sparc_init_machine_status`.

This function mutates broad target state and therefore is order-sensitive. CPU feature normalization happens before cost-table selection and param defaults; `sparc_init_modes` must run after final architecture flags are known so mode/register tables match the selected ABI.

### Errata Pass

`sparc_do_work_around_errata` first calls `split_all_insns_noflow` to expose final instruction forms, then walks active RTL instructions. It detects delay-slot sequences, branch targets, load/store attributes, FP div/sqrt sequences, LEON atomic instructions, and register dependencies. It inserts `gen_nop()` before hazardous following instructions or branch targets for:

- UT700: atomic instruction at function entry and load-to-atomic hazards.
- GR712RC: integer branch target landing on FP operation or FP branch.
- Lost div/sqrt: sequences of div/sqrt with intervening FP operations or branches.
- Back-to-back store hazards.
- AT697F: single-word load into odd FP register followed by dependent double FP operation.
- UT699: integer and FP load/load-store dependency windows.

The pass gate enables only when relevant `sparc_fix_*` flags are set.

### Move And Constant Expansion

`sparc_expand_move` handles MEM destinations first, forcing non-register sources into registers before reload. It then rewrites TLS constants through `sparc_legitimize_tls_address`, PIC constants through `sparc_legitimize_pic_address`, and eligible local label references through special `mov{si,di}_pic_label_ref` patterns. Constants going into FP/vector modes are usually forced to constant memory, except VIS zero/all-ones and selected integer-register float constants. Remaining invalid constants are expanded by mode:

- `sparc_emit_set_const32` emits masked high bits followed by low-bit OR for integer constants, or `HIGH`/`LO_SUM` for symbolic constants.
- `sparc_emit_set_symbolic_const64` selects relocation sequences by code model: `CM_MEDLOW`, `CM_MEDMID`, `CM_MEDANY`, and `CM_EMBMEDANY`, with special scratch handling for reload-provided TImode temporaries.
- `sparc_emit_set_const64` analyzes bit ranges and emits short sequences using moves, shifts, sethi, OR/XOR/NOT, or falls back to full decomposition.

The 64-bit constant path intentionally emits intermediate pseudos when possible so CSE can reuse partial constants. During reload, it avoids allocating pseudos and emits longer in-place sequences.

### Comparisons, Branches, And TFmode

`select_cc_mode` chooses SPARC CC modes for integer and floating comparisons, including special CCNZ/CCV/CCC variants. `gen_compare_reg_1` emits compare RTL and chooses `%icc`, `%fcc`, or V9 `%fcc0..3`; V9 FP compares use a small local CSE cache keyed by operand pointers.

`emit_scc_insn` prefers addx/subx/addxc or V9 conditional moves for setcc expansion, falls back to branch sequences, and rewrites soft TFmode comparisons through `sparc_emit_float_lib_cmp`. `emit_conditional_branch_insn` picks UA2011 `cbcond`, V9 branch-on-register, or normal CC branches. Output helpers (`output_ubranch`, `output_cbranch`, `output_cbcond`, `output_v9branch`) choose instruction templates, reverse conditions for far branches, add prediction suffixes from profile notes, and insert NOPs where cbcond/control-transfer hazards or delay-slot rules require them.

TFmode arithmetic and conversion are split between hard quad operations (`emit_hard_tfmode_operation`) and ABI-specific soft `_Qp_*` libcalls (`emit_soft_tfmode_*`). Soft TFmode passes TFmode operands by reference, creates stack temporaries for non-memory arguments, marks MEM expressions addressable, and handles buggy quad library return storage when required.

### PIC, GOT, TLS, And Addressing

`sparc_cannot_force_const_mem`, `sparc_legitimate_constant_p`, `constant_address_p`, and `legitimate_pic_operand_p` prevent TLS and PIC-sensitive symbolic constants from being placed in unsafe constant pools or treated as plain operands.

GOT setup uses `sparc_got`, `output_load_pcrel_sym`, and `load_got_register`. Non-VxWorks PIC creates or reuses a GOT register and a helper thunk symbol; VxWorks uses its own load pattern. `check_pic` asserts that PIC-sensitive operands have been properly transformed.

TLS expansion in `sparc_legitimize_tls_address` handles:

- Global dynamic: `tgd_hi22`, `tgd_lo10`, GOT add into `%o0`, call `__tls_get_addr`, libcall block with `REG_EQUAL`.
- Local dynamic: similar base call, then `tldo_hix22`/`tldo_lox10`/add for the symbol offset.
- Initial exec: GOT-relative load, then add to `%g7` or emit Solaris-specific add.
- Local exec: `tle_hix22`/`tle_lox10`, then add to `%g7`.

PIC address legitimization emits GOTDATA operations for `flag_pic == 2`, GOT memory references for normal PIC, handles `CONST` plus expressions recursively, and marks `crtl->uses_pic_offset_table`. `sparc_delegitimize_address` reverses `LO_SUM`, PIC/TLS `UNSPEC`s, and PIC label-ref minus-GOT forms for debug/optimization consumers.

`sparc_legitimate_address_p` accepts register, register+offset, register+register, `LO_SUM`, small absolute constants, selected PIC register plus symbolic forms, and selected offsettable LO10 forms. It rejects unsafe TFmode/TImode REG+REG split cases, TLS LO_SUMs, non-offsettable large displacements, and wrong hard register classes under strict checking.

### Register Modes And Frame Layout

`sparc_init_modes` maps GCC machine modes into compact SPARC mode classes and selects 32-bit or 64-bit hard-register acceptance tables. It also initializes `sparc_regno_reg_class`, with `%g/%o/%l/%i`, FP, extra FP, and FPCC classes adjusted for V8PLUS.

Frame computation is split across `save_global_or_fp_reg_p`, `return_addr_reg_needed_p`, `save_local_or_in_reg_p`, and `sparc_compute_frame_size`. The computation accounts for outgoing arguments, register window save area, global/FP saves, flat-window local/in saves, alloca, leaf optimization, ABI stack alignment, and stack bias. The results are cached in `machine_function` fields.

Prologue generation has two variants:

- `sparc_expand_prologue` handles normal register-window SPARC. It snapshots leaf-register eligibility, computes frame size, emits stack-clash/static probes, emits stack-pointer increments for leaf frames or `save` for non-leaf frames, records CFA notes, establishes frame base, saves global/FP registers, and marks prologue data valid.
- `sparc_flat_expand_prologue` handles flat window mode. It may save local/in registers before frame allocation, establishes the frame with explicit `%sp` arithmetic, optionally creates `%fp`, saves `%o7` to `%i7` if needed, then saves global/FP registers.

Epilogue generation mirrors this. Normal epilogues restore global/FP registers and deallocate leaf frames; non-leaf register-window restore is emitted by return output. Flat epilogues restore global/FP and local/in registers, restore `%o7`, preserve `%fp` through `%g1` when needed, and deallocate the frame.

`output_return` and `output_sibcall` are tightly coupled to delay-slot state. They decide between leaf/flat `jmp %o7+8`, V9 `return %i7+8`, `restore`-combined delay slots, explicit `jmp`, and sibling-call forms that preserve `%o7` for leaf tail calls. `eligible_for_return_delay`, `eligible_for_sibcall_delay`, `eligible_for_restore_insn`, and `epilogue_renumber` validate whether a candidate delay-slot instruction can be combined with `restore`/`return` and optionally rewrite `%i*` registers to `%o*`.

### ABI Argument And Return Layout

The chunk contains a detailed 32-bit and 64-bit ABI implementation. `init_cumulative_args` initializes slot count and prototype/libcall flags. `sparc_promote_function_mode` promotes pointers and subword integers to full word modes. `sparc_pass_by_reference` enforces the ABI limits: 32-bit aggregates/vector floats/large modes by reference, 64-bit aggregates or vectors larger than 16 bytes and modes larger than 16 bytes by reference.

`function_arg_slotno` computes the argument slot and register number, including 64-bit 16-byte alignment padding, integer vector treatment as floating ABI types, named FP arguments in FP registers, variadic/prototypeless behavior, and record/vector handling. Record layout uses `traverse_record_type`, `classify_registers`, `compute_int_layout`, `compute_fp_layout`, `function_arg_record_value`, `function_arg_union_value`, and `function_arg_vector_value` to build `PARALLEL` register descriptions for mixed integer/FP aggregate fields.

`sparc_function_arg_1` returns the actual RTL location for outgoing and incoming args. It handles record/union/vector special cases, prototypeless FP values passed in both FP and integer/memory locations, aggregate integer register modes, and stack fallback. `sparc_arg_partial_bytes` reports split register/stack cases at the final slot. `sparc_function_arg_advance` advances cumulative words with padding and type-size rules. `sparc_function_arg_padding` returns upward padding for 64-bit aggregates.

Return-value handling reuses much of the argument machinery. `sparc_return_in_memory` encodes 32-bit and 64-bit memory-return thresholds. `sparc_struct_value_rtx` returns the 32-bit ABI hidden structure return slot and has special `-mstd-struct-return` logic that inspects and adjusts the return address around the caller's optional `unimp` size marker. `sparc_function_value_1`, `sparc_function_value`, `sparc_libcall_value`, and `sparc_function_value_regno_p` select `%o0/%i0` or `%f0` and construct `PARALLEL` values for 64-bit records, unions, and vectors up to 32 bytes.

Varargs support saves remaining incoming integer argument registers into the parameter save area with `sparc_builtin_saveregs`, starts `va_list` with `sparc_va_start`, and advances/fetches `va_arg` in `sparc_gimplify_va_arg`. The `va_arg` logic handles pass-by-reference types, 64-bit 16-byte alignment, left-justified aggregates, big-endian subword adjustment, indirect loads, and a memcpy temporary for over-word-aligned but unaligned addresses.

### Late Chunk Helpers

`sparc_vector_mode_supported_p` enables vector modes only with VIS. `sparc_preferred_simd_mode` prefers V2SI, V4HI, or V8QI under VIS and otherwise falls back to word mode. `sparc_can_follow_jump` blocks following a crossing jump with a non-crossing jump.

`sparc_emit_float_lib_cmp` emits `_Qp_*` or `_Q_*` quad comparison libcalls and maps ordered/unordered comparison semantics onto integer result tests. `sparc_emit_floatunsdi` and `sparc_emit_fixunsdi` implement unsigned DImode/FP conversions by splitting values around the signed DI limit.

Local allocation helpers switch allocation order based on whether `%o7` is live (`sparc_order_regs_for_local_alloc`) and remap `%i*` to `%o*` for leaf functions (`sparc_leaf_reg_remap`) unless flat mode or fixed/global/FP registers are involved.

The final complete split helpers in this chunk handle reload-completed doubleword memory splits. `sparc_split_reg_mem_legitimate` requires offsettable memory and refuses to split when aligned even registers can use `ldd/std`. `sparc_split_reg_mem` loads high/low words in an overlap-safe order. `sparc_split_mem_reg` stores high then low words. `sparc_split_reg_reg_legitimate` begins immediately after line 9058 and is unresolved in this chunk.

## Dependencies

This chunk depends heavily on GCC RTL, tree, target-hook, reload/LRA, varargs, CFG, scheduling, and DWARF infrastructure included at the top of the file. It also depends on generated SPARC machine-description functions and attributes such as `gen_*` emitters, `CODE_FOR_*` insn codes, `get_attr_type`, `get_attr_length`, `get_attr_branch_type`, `SPARC_*` register constants, `TARGET_*` feature macros, relocation helper patterns, and ABI constants from SPARC target headers.

Subtarget macros alter behavior: `SUBTARGET_OVERRIDE_OPTIONS`, `SUBTARGET_DEFAULT_MEMORY_MODEL`, `SUBTARGET_INSERT_ATTRIBUTES`, `SUBTARGET_ATTRIBUTE_TABLE`, `TARGET_SOLARIS`, `TARGET_VXWORKS_RTP`, `HAVE_SOLARIS_AS`, `HAVE_AS_RELAX_OPTION`, `HAVE_AS_LEON`, `HAVE_GAS_HIDDEN`, `TARGET_THREAD_SSP_OFFSET`, and `TARGET_ALTERNATE_LONG_DOUBLE_MANGLING`. The chunk assumes those macros define platform-specific assembler, linker, TLS, stack protector, memory-model, and attribute behavior.

Runtime/library dependencies include SPARC quad-precision helper symbols (`_Qp_add`, `_Qp_sub`, `_Qp_mul`, `_Qp_div`, `_Qp_sqrt`, `_Qp_*` conversions/comparisons, and 32-bit `_Q_*` comparisons), `__tls_get_addr`, and optional GOT helper thunk symbols such as `__sparc_get_pc_thunk.<reg>` or internal `LADDPC` labels.

## Risks And Edge Cases

- `sparc_option_override` mutates many global option bits; feature implication or disable-order mistakes can silently produce unsupported instruction selections.
- Errata insertion depends on final-ish instruction attributes after splitting. Any MD pattern with wrong type/length/branch attributes can miss a required NOP or add unnecessary NOPs.
- `gen_compare_reg_1` uses static pointer-keyed FP compare caching for V9 FCC registers. It is intentionally narrow and could become stale if reused across transformations with equivalent but not identical RTX objects.
- PIC and TLS handling is sensitive to assembler/linker semantics. VxWorks, Solaris assembler, GOTDATA, code model, and relaxation paths all have special cases.
- Address legitimacy rejects some REG+REG forms to keep later TF/TI and unaligned doubleword splitting valid. Relaxing these checks would risk reload failures.
- 64-bit constant synthesis contains several recursive/heuristic paths and special no-pseudo reload behavior; incorrect bit analysis can generate inefficient or invalid constants.
- Prologue/epilogue logic relies on the snapshot `sparc_leaf_function_p` matching final `crtl->uses_only_leaf_regs` in non-flat mode. Later passes that introduce non-leaf registers can violate the assertion or produce wrong frame assumptions.
- Flat mode saves local/in registers into the caller's register-window save area and has ABI compatibility ordering constraints; frame-pointer and return-address save/restore ordering is delicate.
- Delay-slot combination rewrites RTL and register numbers for return/restore emission. Incorrect eligibility can clobber `%o/%l` registers, access invalid stack-bias addresses, or emit source-location-confusing manual delay slots.
- Aggregate ABI handling recursively classifies fields and treats packed records conservatively. Variable field offsets, zero-sized fields, BLKmode vectors, arrays of FP fields, and partial stack/register splits are all high-risk compatibility areas.
- `sparc_struct_value_rtx` for 32-bit standard struct returns inspects code at the return address and adjusts `%i7`; this depends on psABI caller markers and is inherently fragile around unusual callers.
- `sparc_gimplify_va_arg` uses a memcpy temporary for some alignment cases and notes this may be inefficient; ABI correctness is preferred over optimal register extraction.

## Unresolved Cross-Chunk References

- `sparc_split_reg_reg_legitimate` begins after the chunk boundary; its full legality checks and the related `sparc_split_reg_reg` body are in the next chunk.
- Many hooks declared and registered here have bodies later in `sparc.cc`, including printing, integer assembly, scheduling cost hooks, builtins, vector permutation, secondary reload, hard-register hooks, atomic/fenv helpers, thunk output, ASAN/DWARF/file-end hooks, and final cost functions.
- Generated insn emitters and predicates such as `gen_tgd_*`, `gen_mov*_pic_*`, `gen_window_save`, `gen_probe_stack_range`, `gen_cbranchcc4`, `gen_add*`, and `CODE_FOR_*` are defined in SPARC machine-description generated code outside this source chunk.
- Subtarget-specific behavior is controlled by macros and hooks from configuration headers outside this file; this chunk often branches on them but does not define their platform contracts.
- The `gt-sparc.h` GC metadata include appears at the end of the source file, outside this chunk, while GTY roots are declared here.


### chunk_097388b23ff7_0002 lines 9059-13991

# Chunk Research: chunk_097388b23ff7_0002

Source path: `sources/gcc/gcc/config/sparc/sparc.cc`
Line range: 9059-13991

## Overview

This chunk covers a large late section of GCC's SPARC target implementation. It starts at the closing tail of a preceding move-splitting helper, then defines move splitting for wide register/memory moves, `ldd`/`std` peephole validation, assembler operand/address printing, integer object assembly, `.proc` type codes, nested-function trampoline emission, scheduler cost hooks, deferred switch table output, 64-bit high-bit tracking, profiling, Solaris section output, sibling-call eligibility, libfunc naming, SPARC FPU/VIS builtin registration/expansion/folding, RTL costs, register move/reload hooks, thunk output, file-end GOT helper emission, memory barriers and atomics, vector permutation/init expansion, conditional moves, register-mode policy, floating-point environment expansion, and final target hooks through `#include "gt-sparc.h"`.

The code is mostly target-hook and expander infrastructure. It mutates GCC RTL streams, target global flags/state, builtin tables, section/file output, and several SPARC-specific globals such as deferred case-vector lists and leaf/PIC/GOT state.

## APIs

- Move and peephole helpers: `sparc_split_mem_reg`, `sparc_split_reg_reg_legitimate`, `sparc_split_reg_reg`, `registers_ok_for_ldd_peep`, `mems_ok_for_ldd_peep`, `widen_mem_for_ldd_peep`, `register_ok_for_ldd`, and `memory_ok_for_ldd` validate/split wide moves and identify legal paired load/store opportunities.
- Assembler output hooks: `sparc_print_operand_punct_valid_p`, `sparc_print_operand`, `sparc_print_operand_address`, `sparc_assemble_integer`, `sparc_type_code`, Solaris `sparc_solaris_elf_asm_named_section`, `sparc_output_dwarf_dtprel`, `sparc_output_cfi_directive`, `sparc_dw_cfi_oprnd1_desc`, `sparc_file_end`, and optional `sparc_mangle_type`.
- Trampoline/profiling/thunk codegen: `sparc32_initialize_trampoline`, `sparc64_initialize_trampoline`, `sparc_trampoline_init`, `sparc_profile_hook`, `emit_and_preserve`, `sparc_output_mi_thunk`, and `sparc_can_output_mi_thunk`.
- Scheduling and cost hooks: `supersparc_adjust_cost`, `hypersparc_adjust_cost`, `leon5_adjust_cost`, `sparc_adjust_cost`, `sparc_sched_init`, `sparc_use_sched_lookahead`, `sparc_issue_rate`, `sparc_branch_cost`, `sparc_rtx_costs`, and `sparc_register_move_cost`.
- Case-vector and 64-bit helpers: `sparc_defer_case_vector`, `sparc_output_addr_vec`, `sparc_output_addr_diff_vec`, `sparc_output_deferred_case_vectors`, `set_extends`, `sparc_check_64`, `output_v8plus_shift`, and `output_v8plus_mult`.
- ABI/runtime setup: `sparc_function_ok_for_sibcall`, `sparc_init_libfuncs`, `sparc_init_machine_status`, `sparc_asan_shadow_offset`, `sparc_frame_pointer_required`, `sparc_can_eliminate`, `sparc_conditional_register_usage`, `sparc_use_pseudo_pic_reg`, and `sparc_init_pic_reg`.
- Builtin support: the `sparc_builtins` enum, `sparc_builtins[]`, `sparc_builtins_icode[]`, `check_constant_argument`, `def_builtin`, `def_builtin_const`, `sparc_init_builtins`, `sparc_fpu_init_builtins`, `sparc_vis_init_builtins`, `sparc_builtin_decl`, `sparc_expand_builtin`, `sparc_vis_mul8x16`, `sparc_handle_vis_mul8x16`, and `sparc_fold_builtin`.
- Atomics and vector expansion: `sparc_emit_membar_for_model`, `sparc_expand_compare_and_swap_12`, `sparc_expand_compare_and_swap`, `sparc_expand_vec_perm_bmask`, `sparc_vectorize_vec_perm_const`, `sparc_get_mask_mode`, `vector_init_bshuffle`, `vector_init_fpmerge`, `vector_init_faligndata`, `sparc_expand_vector_init`, `sparc_expand_conditional_move`, and `sparc_expand_vcond_mask`.
- Register/reload/mode hooks: `sparc_preferred_reload_class`, `sparc_secondary_reload`, `sparc_secondary_memory_needed`, `sparc_secondary_memory_needed_mode`, `sparc_regmode_natural_size`, `sparc_hard_regno_nregs`, `sparc_hard_regno_mode_ok`, `sparc_modes_tieable_p`, `sparc_cstore_mode`, `sparc_atomic_assign_expand_fenv`, `sparc_can_change_mode_class`, `sparc_constant_alignment`, `sparc_zero_call_used_regs`, and `sparc_c_mode_for_floating_type`.

## Control Flow

Move splitting is local and RTL-emitting. `sparc_split_mem_reg` splits a wide store into high/low `MODE` stores. `sparc_split_reg_reg_legitimate` accepts hard register pairs after reload, with extra VIS3 integer/FP register transfers. `sparc_split_reg_reg` emits high/low moves and reverses order when destination high overlaps source low. The `ldd`/`std` peephole helpers require even hard registers, non-volatile aligned memory, same base register, consecutive offsets, and no first-load address dependency on the first destination register.

Operand printing is a switch on print modifier code. Punctuation modifiers implement delay-slot/no-op and SPARC ABI return-address details; letter modifiers print restore-adjusted registers, register-pair names, condition registers, addresses, logical opcode names, condition mnemonics, sign-extended immediates, and FSR/memory operands. The default path prints registers, bracketed memory, `%hi`, `lo_sum`, or target constants. Address printing handles register, register-plus-offset, register-plus-index/symbol, `LO_SUM`, PIC label differences, and absolute constants.

Trampoline initialization emits either four 32-bit instructions plus cache flushes for 32-bit SPARC or a 64-bit trampoline with PC-relative loads of embedded context/function pointers. `sparc_trampoline_init` forces function/static-chain addresses into `Pmode` registers and dispatches by `TARGET_ARCH64`.

Scheduler hooks adjust dependency costs by CPU. SuperSPARC adds penalties for load/store-address/shift dependencies and suppresses some integer anti/output costs. HyperSPARC/Sparclite86x handle store-address, store-load address equality, compare-to-branch, and FP compare branch latency. LEON5 penalizes ALU-to-store-data and FPU anti-dependencies. The generic hook dispatches on `sparc_cpu`; lookahead and issue rate also switch on processor family.

Deferred case-vector output appends vectors to either absolute or difference lists, then `sparc_output_deferred_case_vectors` switches back to the current function section, aligns to function boundary, emits all queued vectors, and clears both global lists. `sparc_check_64` walks backward from an instruction, or from the last insn when a register has a single DF def, using `set_extends` to decide whether a register's high bits are zero, sign-extended, or unknown.

Builtin initialization first registers FPU builtins when `TARGET_FPU`, then VIS builtins when `TARGET_VIS`. VIS setup builds many vector/scalar function types and conditionally registers families for VIS1, VIS2, VIS3, VIS3B, VIS4, and VIS4B. `sparc_expand_builtin` derives the MD builtin code, allocates/validates a result register, expands arguments, enforces immediate-argument predicates for dictionary-unpack and shifted-compare builtins, rewrites FSR pointer arguments to `MEM`, adapts scalar modes to singleton vector modes, emits the selected `GEN_FCN`, and returns the result or `const0_rtx`. `sparc_fold_builtin` constant-folds ignored pure builtins, `fexpand`, selected 8x16 multiply builtins, `fpmerge`, and `pdist`/`pdistn`.

Thunk output builds a minimal RTL function body. It selects incoming/outgoing argument registers based on flat mode and delayed-branch availability, adjusts the `this` pointer by `delta` and optional negative virtual-call offset, emits either a normal sibling call or manual jump sequence, runs branch shortening and final assembly output, then restores `reload_completed` and `epilogue_completed`.

Atomic compare-and-swap expansion emits pre/post membars according to the requested memory model. QI/HI CAS is synthesized with a 32-bit CAS loop over the containing aligned word, using endian-sensitive byte/halfword bit positions, masks, retry-on-interference logic, and result extraction. SI/DI CAS directly emits the machine pattern and computes the boolean result with `emit_store_flag`.

Vector permutation uses VIS2 `bmask`/`bshuffle`: constant V8QI permutations build a nibble mask from `vec_perm_indices`, while non-byte modes rely on generic lowering to V8QI. Vector initialization prefers constant vectors, direct scalar moves for single-element or word-pair cases, VIS2 bshuffle for splats, VIS fpmerge/faligndata fallbacks for all-same V8QI/V4HI, and stack temporaries for general mixed values.

## State

- Global SPARC codegen state read or mutated here includes `sparc_cpu`, `sparc_costs`, `sparc_memory_model`, `sparc_code_model`, `sparc_leaf_function_p`, `sparc_indent_opcode`, `sparc_std_struct_return`, `got_helper_needed`, `got_helper_rtx`, `got_register_rtx`, `pic_offset_table_rtx`, `reload_completed`, and `epilogue_completed`.
- Deferred switch data is stored in GC roots `sparc_addr_diff_list` and `sparc_addr_list` until `sparc_output_deferred_case_vectors` emits and clears them.
- Builtin state is held in GC root `sparc_builtins[SPARC_BUILTIN_MAX]` and parallel `sparc_builtins_icode[]`; enum ordering encodes contiguous groups for dictionary-unpack and shifted-compare constant checks.
- Register allocation policy mutates `fixed_regs`, `global_regs`, `sparc_leaf_regs`, and `crtl->uses_only_leaf_regs`; it honors user-fixed application registers and reserves `%g4`, `%g5`, PIC, FPU, V9 FP/FCC, and GSR registers depending on target flags.
- RTL expansion functions mutate the current instruction stream through `emit_insn`, `emit_move_insn`, `emit_call_insn`, `emit_jump_insn`, labels, barriers, temporary stack slots, and inserted entry-edge PIC initialization.
- File/assembler state is written through `asm_out_file`, section switching, labels, CFI directives, deferred GOT helper output, Solaris file-end hooks, and executable-stack indication.
- Floating environment expansion builds temporary `tree` variables for FSR save/restore and composes `hold`, `clear`, and `update` expressions used by atomic floating-point assignment lowering.

## Dependencies

- GCC RTL/tree infrastructure: `rtx`, `rtx_insn`, `tree`, `machine_mode`, `insn_code`, `reg_class_t`, `HARD_REG_SET`, `dw_cfi_ref`, `emit_*`, `gen_rtx_*`, `GEN_FCN`, `insn_data`, `PATTERN`, `SET_SRC`, `SET_DEST`, `df`, `DF_REG_DEF_COUNT`, and many mode/code predicates.
- SPARC target macros and generated patterns: register predicates/classes (`SPARC_INT_REG_P`, `SPARC_FP_REG_P`, `FP_REG_CLASS_P`), register numbers, ABI constants, stack bias/alignment, code model flags, VIS feature flags, memory model flags, and generated `gen_*` patterns such as CAS, membar, VIS bmask/bshuffle/faligndata, sibcall, flush, and v8plus arithmetic.
- Assembler/output dependencies: `output_addr_const`, `output_address`, `assemble_integer_with_op`, `assemble_aligned_integer`, `default_assemble_integer`, `ASM_OUTPUT_*` case-vector/label/align macros, Solaris section helpers, DWARF CFI helpers, and section-selection APIs.
- Builtin dependencies: `add_builtin_function`, `build_function_type_list`, vector type builders, builtin decl lookup, SPARC machine-description `CODE_FOR_*` values for all FPU/VIS intrinsics, and frontend folding/tree builders.
- Cost and scheduling dependencies: machine-description attributes (`get_attr_type`, `TYPE_*`), `recog_memoized`, `fpop_insn_p`, `sparc_costs` fields, and generic `rtx_cost`.
- Runtime/libfunc dependencies: `MCOUNT_FUNCTION`, `NO_PROFILE_COUNTERS`, Sun/SPARC ABI libfunc names (`.umul`, `.div`, `_Q_*`, `__mul64`, conversion helpers), optional `__enable_execute_stack`, and optional GOT helper emission.
- Cross-file target hook wiring is outside this chunk: these static functions are referenced by the SPARC `targetm` hook initializer and by generated GCC backend code elsewhere in `sparc.cc`/headers.

## Risks

- Boundary risk: line 9059 begins with closing braces from a previous helper, so this chunk alone does not identify the preceding function or the branch state that reaches this boundary.
- Operand printing is modifier-sensitive and ABI-sensitive. Small changes to `%#`, `%*`, `%(`, `%)`, `%Y`, condition-code modes, `LO_SUM`, or PIC difference formatting can silently emit invalid or ABI-incompatible assembly.
- `sparc_print_operand` assumes many operands have the expected RTL shape and may call `output_operand_lossage` or `gcc_unreachable`; MD pattern constraints must stay synchronized with these cases.
- Peephole `ldd`/`std` validation relies on exact register parity, memory alignment, non-volatility, and base-plus-constant forms. Missing an address dependency can miscompile paired loads where the first loaded register is also the base.
- `sparc_check_64` is a heuristic backward scan. It deliberately gives up at unknown control flow unless a single-def condition is known; overtrusting it would corrupt V8+ wide multiply/shift output.
- Trampoline code embeds raw instruction opcodes and CPU-specific cache flush assumptions. Opcode, alignment, or flush changes affect nested functions and executable-stack behavior.
- Builtin enum order is a correctness contract. The dictionary-unpack and shifted-compare enum ranges must remain contiguous for constant-argument validation, and every registered `CODE_FOR_*` pattern must match the declared function type and operand predicates.
- VIS builtin registration has many target-feature splits by `TARGET_ARCH64`, `TARGET_VIS*`, and vector lane type. A wrong type descriptor can expose a builtin with the wrong ABI or create invalid RTL during expansion.
- QI/HI compare-and-swap synthesis depends on big-endian byte/halfword position transforms, volatile propagation, alias barrier memory, and retry-loop correctness. Edits here can break atomicity or return the wrong old value.
- `sparc_output_mi_thunk` temporarily forces global compiler state (`reload_completed`, `epilogue_completed`, leaf flags) and manually emits/finalizes RTL. Early exits or state leaks would affect later code generation.
- Register usage hooks mutate global allocation arrays based on target flags and user `-ffixed` settings; mistakes can reserve allocatable registers or allocate architecturally unavailable FP/FCC registers.
- File-end GOT helper emission conditionally creates a linkonce hidden function or raw label and emits CFI only under DWARF support. It depends on previous chunks setting `got_helper_needed` and `got_helper_rtx` correctly.

## Unresolved Cross-Chunk References

- The function ending at the first visible lines precedes line 9059; its name, purpose, and state are outside this chunk.
- Target hook registration that connects many static functions in this chunk to GCC's `targetm` is outside the visible range.
- Definitions of SPARC register classes, target flags, ABI constants, processor enum values, code-model constants, memory-model enum values, and `sparc_costs` layout are in surrounding headers or earlier chunks.
- Generated instruction patterns and `CODE_FOR_*` values used by trampoline flushes, VIS builtins, CAS, membar, v8plus shifts/multiplies, conditional moves, and vector operations come from SPARC machine-description files, not this chunk.
- Helper implementations referenced here but not defined in the range include PIC/GOT address loading, symbolic constant emission, floating-library compare emission, target address predicates, `mem_min_alignment`, `only_leaf_regs_used`, `load_got_register`, `sparc_legitimize_pic_address`, `sparc_emit_set_symbolic_const64`, and Solaris support routines.
- Later use of the final target-hook functions is generated through `gt-sparc.h` and GCC hook tables outside this chunk; this range ends immediately after the last local hook definitions.

