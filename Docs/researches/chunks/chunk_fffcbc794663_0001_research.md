# Chunk Research: chunk_fffcbc794663_0001

Source path: `sources/gcc/gcc/config/ia64/ia64.cc`  
Line range: 1-8993

## Scope And Role

This chunk is the first and larger part of GCC's IA-64 backend implementation file. It establishes target-global state, declares most local helpers, installs the IA-64 `targetm` hooks, and implements major backend subsystems through the beginning of final bundling:

- target attributes and address-area metadata;
- constant/address legality and symbolic/TLS address expansion;
- move, compare, vector, call, and atomic RTL expansion helpers;
- frame layout, prologue/epilogue generation, return-address handling, and register-save bookkeeping;
- ABI argument, varargs, return-value, trampoline, register-mode, reload, and operand-printing hooks;
- option override and per-function machine status initialization;
- instruction-group stop-bit dependency analysis;
- scheduler hooks for IA-64 issue rules, stop placement, memory-operation throttling, and speculation;
- the start of the dynamic bundle-state search machinery.

The chunk ends at line 8993 inside `get_max_pos`; final bundling helpers, machine reorg, unwind output, builtins, vector permutation, section selection, mode/mangling helpers, and the final `TARGET_INITIALIZER` continuation are outside this chunk.

## APIs And Entry Points

Visible target-hook bindings:

- Attribute/builtin hooks: `TARGET_ATTRIBUTE_TABLE`, `TARGET_INIT_BUILTINS`, `TARGET_FOLD_BUILTIN`, `TARGET_EXPAND_BUILTIN`, `TARGET_BUILTIN_DECL`, and `TARGET_ATTRIBUTE_TAKES_IDENTIFIER_P`.
- Assembly hooks: data directives, `TARGET_ASM_INTEGER`, prologue/body/epilogue hooks, operand printers, small-data predicate, file start, declaration globalization, DWARF DTP-relative output, unwind/personality/section init hooks, and IA-64 debug-unwind selection.
- Scheduler hooks: issue rate, dependency cost adjustment, variable issue, init/finish, ready-list reorder, dependency-evaluation, DFA lookahead/pre-cycle/new-cycle hooks, scheduler-context save/restore hooks, and speculative-load/check hooks.
- Calling convention hooks: sibcall validation, argument location/advance/partial bytes/padding/boundary, raw register modes, struct value, return-in-memory, function/libcall values, incoming varargs, strict argument naming, and `va_arg` gimplification.
- RTL and register hooks: move/memory/RTX costs, unspec trap behavior, machine-dependent reorg, section-info encoding, scalar/vector mode support, address/constant legality, cannot-force-const-mem, mode tieability, hard-register mode/nregs, mode class changes, reload class selection, trampoline initialization, delayed sched2/vartrack, vector permute hook, constant alignment, and zero-call-used-registers.

Prominent externally visible IA-64 helpers implemented in this chunk include:

- `ia64_move_ok`, `ia64_load_pair_ok`, `addp4_optimize_ok`, `ia64_depz_field_mask`.
- `ia64_expand_load_address`, `ia64_expand_move`, `ia64_emit_cond_move`, `ia64_split_tmode_move`, `ia64_expand_movxf_movrf`, `ia64_expand_compare`.
- Vector helpers `ia64_expand_vecint_cmov`, `ia64_expand_vecint_minmax`, `ia64_unpack_assemble`, `ia64_expand_unpack`, and `ia64_expand_widen_sum`.
- Call and atomic helpers `ia64_expand_call`, `ia64_split_call`, `ia64_reload_gp`, and `ia64_expand_atomic_op`.
- Frame and return helpers `ia64_initial_elimination_offset`, `ia64_expand_prologue`, `ia64_start_function`, `ia64_expand_epilogue`, `ia64_direct_return`, `ia64_return_addr_rtx`, `ia64_split_return_addr_rtx`, `ia64_hard_regno_rename_ok`, and `ia64_debugger_regno`.
- ABI and output helpers `ia64_vms_output_aligned_decl_common`, `emit_safe_across_calls`, `ia64_secondary_reload_class`, and `ia64_init_expanders`.

Several hook targets are only declared or bound here and are implemented in later chunks, including `ia64_reorg`, `process_epilogue`, `ia64_output_mi_thunk`, `ia64_select_rtx_section`, `ia64_section_type_flags`, libfunc initialization variants, type mangling/diagnostic helpers, C mode helpers, builtin functions, mode support predicates, vector permutation expansion, unwind emission, and later bundling routines.

## Data And State

Global and static state visible in this chunk:

- `ia64_asm_output_label` communicates between assembly label output macros.
- Register-name arrays map IA-64 stacked registers to raw `r32`-`r127`, `inN`, `locN`, and `outN` spellings for prologue/epilogue output.
- `ia64_section_threshold` stores the small-data threshold derived from `-G`.
- `bundling_p` and `ia64_final_schedule` control scheduler/bundler behavior.
- `current_frame_info` stores computed frame size, spill offsets, register masks, register-stack counts, and saved-register locations for the current function.
- `emitted_frame_related_regs` freezes frame-related special-register save locations once they have been emitted, preventing later recomputation from renaming them.
- GC-managed cached RTX/tree state includes `small_ident1`, `small_ident2`, `gen_tls_tga`, `thread_pointer_rtx`, and `cmptf_libfunc`.
- `spill_fill_data` tracks one or two iterator registers used to emit compact save/restore memory references.
- Stop-bit analysis uses `rws_sum`, `rws_insn`, `first_instruction`, and `in_safe_group_barrier` to model register writes inside the current instruction group.
- Scheduler state includes DFA resources (`dfa_stop_insn`, `dfa_pre_cycle_insn`, `temp_dfa_state`, `prev_cycle_state`), last issued instruction, stop flags indexed by UID, speculation counters, current cycle, and memory-reference counters.
- Bundling state begins with `bundle_state`, `index_to_bundle_states`, `bundle_states_num`, allocation/free chains, `bundle_state_table`, and `ia64_nop`.

Most of this state is per compilation process but logically scoped to the current function or current scheduling pass. The code relies on explicit initialization/reset points such as `ia64_compute_frame_size`, `ia64_init_expanders`, `init_insn_group_barriers`, `ia64_sched_init`, scheduler context hooks, and bundle-state init/finish functions.

## Control Flow

Target initialization first defines attribute tables and `#undef/#define`s hook macros. `target-def.h` was included before these hook definitions, so the final `TARGET_INITIALIZER` expansion later in the file uses these overrides.

Attribute handling flows from `ia64_attribute_takes_identifier_p` into handlers for `model`, OpenVMS `common_object`, and `version_id`. The `model("small")` attribute is validated only for static/external variables, encoded into `SYMBOL_REF_FLAGS` by `ia64_encode_section_info`, and later affects address-generation decisions through small-address predicates.

Address and move expansion is split into legality predicates and expanders. `ia64_legitimate_address_p` accepts base, post-inc/dec, and post-modify forms with IA-64 displacement constraints. `ia64_legitimate_constant_p` mirrors move/address expansion constraints, rejects TLS constants as general constants, and allows selected vector constants. `ia64_expand_move` special-cases symbolic addresses: it extracts addends, dispatches TLS symbols to `ia64_expand_tls_address`, preserves aligned-symbol offsets where possible, and asks `ia64_expand_load_address` to emit PIC/GOT/function-descriptor load sequences after reload.

TLS control flow covers all four models. Global-dynamic and local-dynamic create libcall blocks to `__tls_get_addr`; initial-exec loads a TPREL value and adds the thread pointer; local-exec emits TPREL addition directly or through a 64-bit sequence. Addends are split into high/low parts where the instruction forms require it.

Move splitting handles IA-64 post-reload constraints for TImode/TFmode and XF/RF mode. `ia64_split_tmode_move` decomposes register, constant, and memory operands into DImode halves, carefully ordering overlapping register/memory cases and repairing auto-increment side effects with `REG_INC` notes. `ia64_expand_movxf_movrf` avoids hard GR/FR XF transfers by using TImode moves, DImode halves, or stack temporaries.

Compare and vector expansion emit backend-specific RTL sequences. Scalar compares either reuse BImode predicates, call HP-UX `_U_Qfcmp` for TFmode, or create a predicate register. Integer vector compare/cmov/minmax logic canonicalizes conditions, synthesizes unsigned comparisons with saturating subtract or sign-biasing, and builds bitwise select operations. Unpack and widening-sum helpers use constant vector permutations through `ia64_expand_vec_perm_const_1`.

Call expansion chooses no-GP or GP-using patterns based on PIC mode. Split calls resolve indirect IA-64 function descriptors by loading code and GP words, emit the final branch-register call, and reload `gp` when required. Atomic expansion prefers `fetchadd` for supported add/sub immediates and otherwise emits a compare-and-swap loop around `ar.ccv`, with memory-model-specific acquire/release pattern choices.

Frame generation is driven by `ia64_compute_frame_size`. It computes input/local/output/rotating register-stack counts, decides which GR/FR/BR/PR/AR registers must be saved, assigns special-register saves either to local/call-clobbered GRs or stack slots, aligns spill and pretend-arg areas, and finalizes `current_frame_info`. Prologue expansion emits optional register-stack `alloc`, frame pointer setup, stack adjustment/probing, varargs spills, special-register saves, GR/BR/FR spills, unwind notes, and iterator fixups. Epilogue expansion reverses this process, restores special state in the required order, deallocates the frame, handles EH SP/BSP restoration, and emits either return or sibcall register-window conversion.

ABI argument control flow uses `ia64_function_arg_1` and `ia64_function_arg_advance` over `CUMULATIVE_ARGS`. It enforces an eight-slot argument register window, skips slots for alignment, treats OpenVMS specially, detects homogeneous floating-point aggregates, duplicates unprototyped FP arguments into FR and GR locations, and uses `PARALLEL` return values for split or endian-sensitive placements. Return-value hooks mirror this by returning HFAs in FR registers, normal scalars in FR/GR return registers, large values in memory, and endian/XF/RF aggregate cases as register-location `PARALLEL`s.

Stop-bit analysis recursively walks RTL patterns with `rtx_needs_barrier`, models predicated and unconditional writes in `rws_sum`, handles special IA-64 resources not directly exposed in RTL (`REG_RP`, `REG_AR_CFM`, `REG_VOLATILE`, UNAT bits), and inserts or requests instruction-group barriers at labels, basic-block boundaries, calls, jumps, volatile asms, allocs, returns, postmodify addresses, and speculative checks. `emit_insn_group_barriers` assumes a final scheduler already placed most stops; `emit_all_insn_group_barriers` is the full fallback.

Scheduler control flow uses DFA hooks to adjust issue decisions. Ready-list reorder moves unrecognized insns/asms, defers instructions needing stop bits in final scheduling, and limits memory operations per modulo-4 cycle bucket. `ia64_variable_issue` records issued instructions, validates that no stop is needed, updates stop flags, tracks data speculation, and records memory references. `ia64_dfa_new_cycle` inserts stop transitions into DFA state when group barriers or call/unknown-bundling boundaries require them. Scheduler context functions snapshot and restore DFA, stop-bit, speculation, and memory-counter state for selective scheduling.

Speculation hooks map load modes to arrays of generated speculative-load/check patterns. `ia64_set_sched_flags` enables data/control speculation based on optimization, scheduler kind, reload phase, and `-m` scheduling flags. `ia64_speculate_insn` recognizes eligible loads, avoids check instructions, and returns replacement patterns for data, control, or combined speculation. `ia64_gen_spec_check` builds either branchy or simple recovery checks depending on whether `ia64_needs_block_p` says a recovery block is required.

Bundling control flow starts by representing each partial bundle candidate as a `bundle_state` with DFA state, cost, nop counts, accumulated slot count, branch-slot deviation, and middle-bundle stop count. The hash table retains the best state for each `(insn_num, dfa_state)` key. `issue_nops_and_insn` clones an origin state, tries pre-nops, the instruction, optional bundle-ending nops, stop handling, and cost updates. The chunk ends before `get_max_pos` finishes.

## Dependencies

This chunk depends heavily on GCC middle-end and RTL infrastructure: `rtx`, `tree`, `machine_mode`, DF liveness, reload/LRA state, scheduler DFA APIs, target hook macros, optabs, libcall helpers, varasm/output hooks, diagnostics, alias sets, and generated recognizer/pattern functions from IA-64 `.md` files.

IA-64-specific dependencies include register-number macros (`GR_REG`, `FR_REG`, `BR_REG`, `PR_REG`, `AR_*`, `IN_REG`, `LOC_REG`, `OUT_REG`), ABI constants (`MAX_ARGUMENT_SLOTS`, return slots, stack alignment, GP/PIC conventions), operand predicates/constraints (`satisfies_constraint_*`, `symbolic_operand`, `small_addr_symbolic_operand`, `fetchadd_operand`, etc.), generated attributes (`itanium_class`, `type`, `speculable*`, `check_load`, `first_insn`), and generated insn constructors such as `gen_alloc`, `gen_gr_spill`, `gen_mov*_speculative`, `gen_*_check_*`, call patterns, spill/restore patterns, stack-probe patterns, and vector arithmetic patterns.

Compile-time feature macros alter behavior throughout: `TARGET_ABI_OPEN_VMS`, `TARGET_HPUX`, `TARGET_ILP32`, `TARGET_TLS64`, `TARGET_NO_PIC`, `TARGET_AUTO_PIC`, `TARGET_CONST_GP`, `TARGET_GNU_AS`, `HAVE_AS_TLS`, `TARGET_REG_NAMES`, `TARGET_VOL_ASM_STOP`, `TARGET_EARLY_STOP_BITS`, endian flags, optimization flags, stack-checking flags, selective scheduling flags, and many IA-64 scheduler tuning variables.

## Risks And Edge Cases

- The chunk boundary is inside `get_max_pos`, so final bundling behavior cannot be validated from this slice alone.
- `current_frame_info` is reused by frame, debug, unwind, return-address, rename, and output code. Any mismatch between `ia64_compute_frame_size`, prologue emission, epilogue emission, and `ia64_split_return_addr_rtx` can corrupt unwinding or return-address materialization.
- `emitted_frame_related_regs` intentionally freezes special-register save choices. Recomputing frame size after some frame-related code has been emitted can only be safe if all callers respect this freeze.
- Several comments mark known fragile areas: PR 28490 symbolic constants, incomplete RTX costs, XF/RF GR/FR reload difficulty, varargs/HFA corner cases, OpenVMS ABI setup emitted from argument hooks, and exact sync required between BR0 spill offsets and prologue layout.
- IA-64 argument passing has multiple special cases: HFA placement, unprototyped FP duplication, big-endian subword alignment, OpenVMS register type metadata, partial stack/register arguments, and TF/TC exceptions. Small changes can silently break ABI compatibility.
- TLS expansion relies on correct addend splitting and on `cannot_force_const_mem` keeping TLS symbols out of constant pools.
- Stop-bit analysis is a custom recursive RTL interpreter. Unhandled `UNSPEC` codes, new pattern shapes, or incorrect `recog_memoized` special cases can lead either to assembler-invalid instruction groups or unnecessary stops.
- Scheduler state is stored in globals and copied into scheduler contexts. The context struct uses fixed arrays tied to `NUM_REGS` and must remain synchronized with stop-bit state definitions.
- Speculation support relies on parallel arrays indexed by `ia64_mode_to_int`. Adding or re-enabling modes such as TImode requires updating load/check generator arrays and generated patterns consistently.
- Bundling state ranking balances cycle cost, nop count, branch slot position, and middle-bundle stops. Later code determines whether these partial states produce valid templates; this chunk alone cannot verify final bundle emission.

## Unresolved Cross-Chunk References

- `get_max_pos` starts at lines 8986-8993 and is incomplete in this chunk. The remainder, `get_template`, `important_for_bundling_p`, `unknown_for_bundling_p`, `bundling`, and final bundle emission continue later.
- `ia64_reorg`, `final_emit_insn_group_barriers`, `emit_predicate_relation_info`, and `process_epilogue` are declared/bound here but implemented outside this line range.
- Unwind-related hooks `ia64_asm_unwind_emit`, `ia64_asm_emit_except_personality`, `ia64_asm_init_sections`, and `ia64_debug_unwind_info` are only declared/bound here.
- Builtin hooks `ia64_init_builtins`, `ia64_expand_builtin`, `ia64_fold_builtin`, and `ia64_builtin_decl` are referenced here but their definitions are outside this chunk.
- Type/mode hooks `ia64_mangle_type`, `ia64_invalid_conversion`, `ia64_invalid_unary_op`, `ia64_invalid_binary_op`, `ia64_c_mode_for_suffix`, `ia64_c_mode_for_floating_type`, `ia64_scalar_mode_supported_p`, `ia64_vector_mode_supported_p`, `ia64_member_type_forces_blk`, `ia64_get_reg_raw_mode`, `ia64_can_change_mode_class`, and vector permutation helpers are not fully visible here.
- Section/libfunc/platform helpers `ia64_in_small_data_p`, `ia64_select_rtx_section`, `ia64_section_type_flags`, `ia64_hpux_function_section`, `ia64_*_init_libfuncs`, and relocation mask helpers are declared or hooked but implemented later.
- The final `struct gcc_target targetm = TARGET_INITIALIZER;` is outside this chunk, so this slice shows hook macro setup but not the final initializer line.
