# Chunk Research: chunk_2e24ccb4116f_0001

Source path: `sources/gcc/gcc/config/frv/frv.cc`
Line range: 1-8898

## Scope

This chunk contains almost all of the FR-V GCC target implementation in `frv.cc`: target hook registration, option and register setup, stack-frame layout, prologue/epilogue expansion, varargs, block move/clear expansion, assembler operand printing, argument and return ABI hooks, address legitimacy and TLS/FDPIC lowering, move emission, conditional branch/move splitting, if-conversion support, trampoline/reload/register-class hooks, VLIW packet reorganization, membar optimization, builtin registration, libfunc naming, and most builtin expansion helpers. The chunk ends at the declaration/signature start for `frv_expand_load_builtin`, so the load builtin body and the final builtin dispatcher are cross-chunk continuations.

## APIs And Hooks

The file initializes `struct gcc_target targetm = TARGET_INITIALIZER` after mapping many target hooks to FR-V functions. Important hook implementations in this range include:

- Assembly hooks: `frv_print_operand`, `frv_print_operand_address`, `frv_print_operand_punct_valid_p`, `frv_function_prologue`, `frv_function_epilogue`, `frv_assemble_integer`, constructor/destructor hooks declared for later, and `frv_asm_output_mi_thunk`.
- Option and register hooks: `frv_option_override`, `frv_conditional_register_usage`, `frv_secondary_reload`, `frv_class_likely_spilled_p`, `frv_hard_regno_nregs`, `frv_hard_regno_mode_ok`, and `frv_modes_tieable_p`.
- Calling convention hooks: `frv_must_pass_in_stack`, `frv_arg_partial_bytes`, `frv_function_arg`, `frv_function_incoming_arg`, `frv_function_arg_advance`, `frv_function_arg_boundary`, `frv_function_value`, `frv_libcall_value`, plus exported helpers such as `frv_init_cumulative_args`, `frv_function_value_regno_p`, `frv_initial_elimination_offset`, `frv_expand_builtin_saveregs`, and `frv_expand_builtin_va_start`.
- Address and constant hooks: `frv_legitimate_address_p`, `frv_legitimize_address`, `frv_legitimate_constant_p`, `frv_cannot_force_const_mem`, `frv_find_base_term`, `frv_legitimate_memory_operand`, and TLS/FDPIC helpers.
- Optimization/reorg hooks: `frv_reorg`, `frv_issue_rate`, packet packing helpers, and membar optimization.
- Builtin hooks: `frv_init_builtins`, `frv_expand_builtin` is only forward-declared here and implemented after this chunk; this chunk defines the builtin tables and most category-specific expansion helpers.

Several functions are non-static because they are referenced by generated machine description code or target macros outside this file, including `frv_stack_info`, `frv_debug_stack`, `frv_expand_prologue`, `frv_expand_epilogue`, `frv_expand_block_move`, `frv_expand_block_clear`, `frv_asm_output_opcode`, `frv_final_prescan_insn`, `frv_dynamic_chain_address`, `frv_return_addr_rtx`, `frv_index_memory`, `frv_emit_move`, `frv_emit_movsi`, move-output helpers, split helpers, if-conversion hooks, `frv_trampoline_size`, `frv_secondary_reload_class`, `frv_adjust_field_align`, `frv_class_max_nregs`, `frv_select_cc_mode`, `frv_acc_group`, and `frv_matching_accg_for_acc`.

## Control Flow

Target initialization starts in `frv_option_override`: it merges CPU defaults with explicit target flags, handles `-mlibrary-pic`, sets small-data defaults, disables unaligned SI assembly output for PIC/FDPIC, enables linked frame pointer and membar optimization defaults, resolves DFA unit codes, initializes the type-to-unit cache, and sets `init_machine_status`.

Stack frame control flow is centered on `frv_stack_info`. It builds register save ranges, determines varargs/stdarg state, scans live callee-saved registers and special registers, chooses single-word versus double-word saves, aligns frame sections, assigns offsets, and caches the result after reload. `frv_expand_prologue` consumes that layout to adjust SP, optionally set FP, store FP/LR/struct/stdarg registers, save standard callee-saved ranges, block scheduling around stdarg saves, and initialize PIC state. `frv_expand_epilogue` reverses the layout: restores SP from FP for dynamic stack cases, restores callee-saved registers, loads LR or chooses LR directly, restores FP, deallocates the frame, handles `eh_return`, and emits or preserves the return address. `frv_function_prologue` also performs final VLIW packing and has a far-jump special case that saves LR in `gr3` and rewrites return patterns when no stack frame exists.

Address and move lowering flow through `frv_emit_move` and `frv_emit_movsi`. TLS `SYMBOL_REF`s are lowered through `frv_legitimize_tls_address`. FDPIC symbols are classified as function descriptors, GOT/GOTOFF/GPREL references, local read-only constants, small-data references, or constant-pool references before emitting the appropriate generated RTL pattern. Non-FDPIC PIC and small-data modes select PIC or SDA base registers. Address legitimacy is stricter for conditional execution and multiword modes: constant offsets must fit 12 bits, TLS symbols are rejected as direct addresses, and register-plus-register addressing is restricted for multiword memory.

Conditional operations use `frv_emit_comparison` to choose CC mode and allocate or use fixed CC registers, then build branch, SCC, conditional move, min/max, abs, and split sequences. The if-conversion hooks (`frv_ifcvt_modify_tests`, `frv_ifcvt_modify_multiple_tests`, `frv_ifcvt_modify_insn`, `frv_ifcvt_modify_final`, `frv_ifcvt_modify_cancel`) inspect liveness, allocate scratch GPR/CR/CC registers, insert deferred check/logical instructions, rewrite constants and memory references into conditional-execution-compatible forms, and either commit or discard the deferred edits.

Machine-dependent reorganization has two related paths. `frv_reorg` runs before final output: it optionally removes redundant membars, registers available nop patterns, estimates branch lengths, walks packets, fills unused integer/media units with nops, and pads fall-through labels. `frv_pack_insns`, called from the assembly prologue path, performs last-minute packet ordering and marks packet members with `PACKING_FLAG_P`, which `frv_asm_output_opcode` later turns into `.p` opcode suffixes during final output.

Builtin initialization creates GCC builtin declarations for FR-V media, accumulator, prefetch, IACC, and volatile read/write APIs. Expansion helpers read tree call arguments, validate immediate/accumulator arguments, coerce operands to required predicates, generate target RTL with `GEN_FCN`, and emit the resulting insns. The chunk reaches `frv_expand_load_builtin` at the boundary; its full control flow is outside this chunk.

## State

Global and static state in this chunk includes:

- `frv_unit_codes` and `frv_type_to_unit`, initialized by option override and used to map instruction attributes to DFA units.
- `frv_nops` and `frv_num_nops`, populated during reorg with `nop`, `mnop`, and `fnop` patterns according to enabled media/floating support.
- `frv_stack_cache`, populated after reload by `frv_stack_info` and cleared in `frv_function_epilogue`.
- `frv_ifcvt`, a static conversion context containing deferred insn lists, temp register allocation state, nested CC rewrite sets, scratch registers, scratch insn bitmap, CR/CC temporaries, and nested-if tracking.
- `regno_reg_class`, filled during option override with the minimal class for each hard register.
- `frv_insn_packing_flag` and `frv_insn_operands`, used by final assembly output to decide `.p` suffix insertion and operand substitution.
- `frv_packet`, the packetizer’s mutable DFA/register/memory/group state, plus `frv_packet_address` for alignment padding.
- Per-function `machine_function` state: `frame_needed` and `has_membar_p`.
- GCC global backend state is read or written in many places: `target_flags`, `flag_pic`, `g_switch_value`, `fixed_regs`, `call_used_regs`, `global_regs`, `crtl`, `cfun`, `frame_pointer_needed`, reload flags, `df_regs_ever_live_p`, and `current_function_static_stack_size`.

The code relies on mode bits in RTL instructions for packing state: `TImode` marks an instruction to be packed with the next instruction, and `VOIDmode` clears it.

## Dependencies

This chunk depends heavily on GCC backend infrastructure from the included headers: RTL constructors and predicates, tree/type APIs, dataflow liveness, reload/LRA hooks, target hooks, scheduler DFA APIs, optabs/libfunc setup, CFG iteration, if-conversion, diagnostics, and assembler output helpers.

Machine-specific dependencies come from FR-V headers and generated files outside this chunk: register numbering and predicates such as `GPR_P`, `FPR_P`, `ACC_P`, `CR_P`, `CC_P`; CPU/target flags such as `TARGET_FDPIC`, `TARGET_PACK`, `TARGET_MEDIA`, `TARGET_HARD_FLOAT`, `TARGET_DWORD`, and `TARGET_OPTIMIZE_MEMBAR`; relocation constants like `R_FRV_GOT12`, `R_FRV_GPREL12`, and TLS relocation IDs; generated insn codes, attributes, predicates, and generators such as `CODE_FOR_optional_membar_*`, `gen_symGOTOFF2reg`, `gen_tls_*`, `gen_stack_adjust`, and `get_attr_type`.

Runtime/ABI dependencies include FR-V calling convention constants (`FIRST_ARG_REGNUM`, `LAST_ARG_REGNUM`, `RETURN_VALUE_REGNUM`, `LR_REGNO`, `FRAME_POINTER_REGNUM`), ABI libfunc names (`__addll`, `__divf`, etc.), trampoline helper `__trampoline_setup`, and assembler support for PIC/FDPIC directives and relocations such as `.picptr`, `#gottlsdesc*`, `#gotoff*`, and `#gprel*`.

## Risks

Stack layout correctness is high risk. `frv_stack_info` combines varargs, struct return, callee saves, LR/FP slots, PIC use, EH return registers, dword pairing, and alignment. Any mismatch between saved offsets, elimination offsets, prologue stores, epilogue loads, or DWARF frame notes can break unwinding or calls.

FDPIC/TLS lowering is fragile because symbolic constants cannot be freely introduced after reload. `frv_emit_movsi` explicitly asserts that FDPIC unspec generation happens before reload, and `frv_legitimate_constant_p` rejects symbolic FDPIC constants that would require the pseudo FDPIC register later. Changes here can create reload-time ICEs or invalid PIC relocations.

Assembler printing assumes address validation already filtered unsafe shapes. For example, `frv_print_operand_memory_reference` can fatal on unexpected `PLUS`, `CONST`, or register forms. If `frv_legitimate_address_p_1` and predicates diverge from print support, valid RTL may become unprintable.

Conditional execution uses global scratch state and liveness-derived allocation. Bugs in `frv_ifcvt` can silently clobber registers, especially around nested conditional execution, scratch constants moved out of conditional form, and rewritten CC/CR pairs.

VLIW packetization mutates final RTL order and encodes packet boundaries in instruction modes. It depends on scheduler DFA behavior, issue-rate flags, branch/EH packet endings, memory/register dependency checks, and nop insertion. Incorrect conflict detection or packet sorting can produce invalid instruction packets even if the original RTL was semantically correct.

Membar optimization removes volatile ordering barriers based on local and successor-block summaries. It treats unknown calls and volatile references conservatively, but address cookies and doubleword equivalence are approximate; missed invalidation of an address or register use could remove a required barrier.

Builtin tables and expansion helpers are hand-aligned with generated instruction operand numbering. Several helpers pass hard-coded operand indices to predicates and `GEN_FCN`; table/MD drift can cause wrong diagnostics, invalid RTL, or ICEs.

## Unresolved Cross-Chunk References

- `frv_expand_load_builtin` begins at lines 8897-8898 but its body continues after this chunk. Its exact handling of `__builtin_read*` return values, membar emission, and `has_membar_p` state belongs to the next chunk.
- Store builtin expansion, special-case builtin expanders, `frv_expand_builtin`, small-data classification `frv_in_small_data_p`, final cost hooks, constructor/destructor output, struct value hook, DWARF TLS output, and `gt-frv.h` inclusion are declared or implied here but implemented after line 8898.
- Many generated instruction patterns, constraints, predicates, register constants, relocation enum values, builtin enum values, and stack structs are referenced from FR-V machine description/header files outside this source chunk.
- The actual machine description templates that call exported helpers such as `output_move_single`, `output_move_double`, `frv_split_*`, and builtin expanders are outside this chunk, so operand ordering assumptions are visible but not independently verifiable here.
