# Chunk Research: chunk_da11a937f3fa_0001

Source: `sources/gcc/gcc/config/arc/arc.cc`  
Line range: 1-9013

## Scope

This chunk covers the opening 9,013 lines of GCC's ARC target implementation. It includes the file prologue and includes, target hook declarations and assignments, ARC-specific attributes, option override and CPU setup, register-class initialization, condition-code selection, ABI argument and return handling, stack frame/prologue/epilogue generation, PIC/TLS address handling, builtin registration and expansion, thunk emission, machine reorg for loops and hazards, small-data handling, local assembly output helpers, and the beginning of `arc_output_addsi`.

The chunk is not a complete source file. The requested range stops inside `arc_output_addsi` immediately after the first 16-bit add/sub forms and at the start of the 32-bit addsi selection path. The rest of `arc_output_addsi` and many later ARC helpers live after line 9013.

## APIs And Entry Points

The visible code installs many GCC target hooks through `TARGET_*` macros before including `target-def.h`. Important hooks defined in this chunk include `arc_override_options`, `arc_conditional_register_usage`, `arc_comp_type_attributes`, `arc_file_start`, `arc_internal_label`, `arc_rtx_costs`, `arc_address_cost`, `arc_encode_section_info`, builtin hooks, MI thunk output, sibling-call eligibility, `arc_reorg`, small-data classification, vector-mode hooks, doloop hooks, secondary reload, hard-reg mode hooks, argument hooks, constant/address legitimacy hooks, frame-pointer hooks, and register/memory move-cost hooks.

The chunk also exposes non-static functions used from ARC machine descriptions or other target files: `arc_secondary_reload_conv`, `make_pass_arc_predicate_delay_insns`, `arc_short_comparison_p`, `arc_select_cc_mode`, `arc_preferred_reload_class`, `gen_compare_reg`, `arc_double_limm_p`, `arc_expand_prologue`, `arc_expand_epilogue`, `arc_check_multi`, `arc_eh_return_address_location`, `arc_pre_reload_split`, `output_shift_loop`, `arc_split_ashl`, `arc_split_ashr`, `arc_split_lshr`, `arc_split_rotl`, `arc_split_rotr`, `arc_print_operand`, `arc_print_operand_address`, `arc_final_prescan_insn`, `arc_initial_elimination_offset`, `arc_file_end`, `arc_legitimate_pic_addr_p`, `arc_raw_symbolic_reference_mentioned_p`, `arc_legitimate_constant_p`, `check_if_valid_regno_const`, `arc_is_longcall_p`, `arc_is_shortcall_p`, `arc_store_addr_hazard_p`, `arc_hazard`, `valid_brcc_with_delay_p`, `compact_sda_memory_operand`, and `arc_asm_output_aligned_decl_local`.

Attribute handlers in this chunk define ARC-specific source-level contracts for `interrupt`, `naked`, `jli_fixed`, `secure_call`, `uncached`, and `aux`, while type attributes such as `long_call`, `medium_call`, `short_call`, and `jli_always` are also registered.

## Control Flow

Startup and option processing flow through `arc_override_options`, which selects the default CPU, derives `arc_cpu_string`, parses deferred ARC options such as `-mirq-ctrl-saved=` and `-mrgf-banked-regs=`, records user-overridden registers, validates CPU feature options via `arc-options.def`, derives implied target flags, sets tuning and size defaults, disables unsupported PIC/delay-slot combinations, and calls `arc_init`. `arc_init` computes multiply costs, rejects invalid FPX/FPU option combinations, warns about unsupported PIC on ARC600-family cores, initializes register tables, and configures operand punctuation.

Compilation then uses the hook layer to classify registers and modes, validate addresses/constants, select condition-code modes, expand comparisons, emit prologues/epilogues, print operands, and run machine reorganization. The prologue path computes a cached `arc_frame_info`, decides whether link/frame/extension registers need saving, chooses ordinary store/load sequences versus `enter`/`leave` or millicode thunks, emits ISR auto-save DWARF notes when needed, saves ZOL/FPX/accumulator state, allocates the remaining stack frame, and ends with a blockage. The epilogue reverses these steps, restores special state first for interrupts where required, handles EH-return stack adjustment, and emits `rtie` or normal return.

Late RTL flow is centered on `arc_reorg`. It marks reorg state, computes basic-block data, runs the hardware-loop rewrite, inserts hazard workaround nops, scans JLI calls, pads returns, and then repeatedly tries to fuse compare-plus-branch pairs into BRcc-style branches while branch lengths are known. It frees instruction-address data before leaving and clears `arc_reorg_in_progress`.

Hardware-loop control uses `arc_can_use_doloop_p`, `arc_invalid_within_doloop`, and the `arc_doloop_hooks` callbacks. `hwloop_optimize` rejects non-innermost, multi-entry, call/asm-containing, too-long, empty, or iterator-conflicting loops, may copy the iterator into `LP_COUNT`, emits `arc_lp`, labels the loop end, and marks the final loop instruction against delay-slot use. `hwloop_fail` lowers failed loop-end patterns to `dbnz`, `lp_count` test, or ordinary decrement-and-branch code.

Builtin expansion first handles special builtins such as `nop`, `rtie`, `sync`, `brk`, `swi`, `sleep`, `clri`, `aligned`, and old/ARCv2 SIMD DMA/vector operations with custom operand checks. Regular builtins are described by `builtins.def`, registered in `arc_init_builtins`, validated against generated insn predicates and constraints, and emitted through `apply_GEN_FCN`.

## State And Invariants

Global target state in this chunk includes `arc_cpu_string`, `arc_selected_cpu`, `arc_jli_sections`, `overrideregs`, `irq_ctrl_saved`, `rgf_banked_register_count`, `arc_punct_chars`, `arc_hard_regno_modes`, `arc_mode_class`, `arc_regno_reg_class`, `arc_tls_symbol`, `output_scaled`, `output_sdata`, and `arc_reorg_in_progress`.

Per-function ARC state is carried by `machine_function`, especially `fn_type`, `frame_info`, and `arc_reorg_started`. `arc_compute_function_type` caches normal/naked/interrupt/FIRQ/ILINK classification from attributes. `arc_compute_frame_size` caches stack layout only after reload completion and records total, locals, outgoing args, pretend args, saved-register bytes, extra link/fp bytes, save mask, millicode range, and return-address-save requirement.

Important invariants include:

- ARC stack sizes are `ARC_STACK_ALIGN`ed and `arc_compute_frame_size` asserts the final total is aligned.
- `gmask` excludes special handling for stack pointer, link register, and hard frame pointer; those are saved/restored through separate decisions.
- Interrupt and fast-interrupt functions may rely on hardware/IRQ auto-save and must not duplicate saves for automatically saved registers.
- `enter`/`leave` and millicode save/restore only apply to contiguous register ranges starting at r13, with stricter limits for each mechanism.
- `arc_legitimate_address_p` intentionally treats most mode-dependent base-plus-offset addresses as legitimate and uses secondary reload for QI/HI large-offset cases instead of globally declaring them mode-dependent.
- Small-data addressing rejects weak, readonly, volatile-cache-sensitive, uncached, and aux variables.
- JLI section emission is accumulated in `arc_jli_sections` and serialized at file end.
- Operand printing uses transient globals `output_scaled` and `output_sdata`; callers must leave them reset after scaled/sdata address output.

## Dependencies

This chunk depends heavily on GCC middle-end and RTL infrastructure from the included headers: `target.h`, `rtl.h`, `tree.h`, `df.h`, `emit-rtl.h`, `recog.h`, `calls.h`, `output.h`, `reload.h`, `cfgrtl.h`, `tree-pass.h`, `builtins.h`, `rtl-iter.h`, `hw-doloop.h`, and `targhooks.h`.

ARC-specific dependencies include generated or neighboring target definitions such as register numbers, predicates, constraints, CPU tables, target flags, attributes, and insn emitters from ARC headers and machine descriptions. Visible examples include `arc_cpu_types`, `arc-options.def`, `builtins.def`, `gen_*` functions, `CODE_FOR_*` insn codes, `TARGET_*` feature macros, ARC register constants such as `LP_COUNT`, `CC_REG`, `R40_REG`, `ARC_FIRST_SIMD_VR_REG`, and predicates/constraints such as `RTX_OK_FOR_BASE_P`, `compact_register_operand`, `brcc_nolimm_operator`, and `satisfies_constraint_*`.

Assembler-facing dependencies include ARC relocation suffixes and section names: `@gotpc`, `@gotoff`, `@pcl`, `@plt`, TLS suffixes, `.jlitab`, `.sbss`, `.cmem*`, `.cpu`, and `.arc_attribute` tags. Runtime/library dependencies include `__tls_get_addr` and millicode save/restore thunks implied by generated RTL patterns.

## Risks

The highest-risk area is stack frame generation. Prologue, epilogue, DWARF CFA notes, interrupt auto-save behavior, EH return, millicode, `enter`/`leave`, FPX auxiliary registers, zero-overhead loop state, and accumulator state all interact through the same frame-size accounting. A local change can compile but still break unwinding, interrupt return, exception redirection, or stack restoration.

PIC/TLS and symbol handling are also fragile. `arc_legitimate_constant_p`, `arc_legitimate_pic_addr_p`, `arc_legitimize_pic_address`, `arc_legitimize_tls_address`, `arc_output_pic_addr_const`, and operand/address printing must agree on the exact `UNSPEC` wrappers and relocation suffixes. Mismatches can produce invalid assembly or illegal constant-pool uses.

Machine reorg relies on instruction lengths, `REG_DEAD` notes, CC liveness, delay-slot state, and architecture-specific hazards. The BRcc fusion loop mutates and deletes compare/branch insns while re-running branch shortening; stale notes or over-aggressive fusion can cause out-of-range branches, wrong condition-code use, or missed hardware erratum nops.

Register-class setup is architecture-sensitive. ARCv1/v2, RF16, HS 64-bit datapath, DPFP, SIMD, multiply-extension registers, and accumulator registers all rewrite fixed/call-used flags and mode masks. Incorrect availability can lead to invalid register allocation or assembler names.

The chunk boundary itself is a risk for research consumers: line 9013 cuts off `arc_output_addsi` before its 32-bit, long-immediate, conditional, and length-only cases. Any conclusion about addsi emission is incomplete without the following chunk.

## Unresolved Cross-Chunk References

The continuation after line 9013 completes `arc_output_addsi` and defines the helpers that follow it, including conditional commutative output, memory copy expansion, aux/uncached/TLS move preparation, instruction-length adjustment, predicate-delay pass execution, address legitimation/delegitimation completion, split move logic, label alignment, epilogue-use hooks, reload address handling, atomics, JLI/secure/uncached/aux attribute implementations, anchor and substitution hooks, register allocation ordering, memory move cost, constant splitting, return-insn eligibility, instruction cost, libm error hooks, final target-hook assignments, `targetm`, and `gt-arc.h`.

Several functions are declared or referenced before their visible definitions in this chunk or later chunks. Examples visible here include `arc_handle_jli_attribute`, `arc_handle_secure_attribute`, `arc_handle_uncached_attribute`, `arc_handle_aux_attribute`, `arc_is_jli_call_p`, `arc_is_secure_call_p`, `arc_is_uncached_mem_p`, `arc_dwarf_register_span`, `arc_no_speculation_in_delay_slots_p`, `arc_register_priority`, `arc_spill_class`, `arc_use_by_pieces_infrastructure_p`, `arc_memory_move_cost`, and `arc_insn_cost`.

The implementation also relies on generated machine-description code and ARC target headers not present in this chunk. To fully validate behavior, cross-reference the ARC `.md` patterns that call these helpers, the target macros defining registers and ABI constants, `arc-options.def`, `builtins.def`, and later target-hook assignments near the end of the file.
