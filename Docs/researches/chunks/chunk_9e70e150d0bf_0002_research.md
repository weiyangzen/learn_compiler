# Chunk Research: chunk_9e70e150d0bf_0002

Source: `sources/gcc/gcc/config/s390/s390.cc`
Line range: 8899-17960

## Scope

This chunk covers a large middle section of the IBM Z / S/390 GCC backend. It starts inside assembler address/operand printing and continues through integer assembly output, instruction scheduling hooks, literal-pool annotation and pool emission, return-address/backchain helpers, frame layout, prologue/epilogue generation, split-stack support, argument and return-value ABI classification, `va_list` lowering, transaction begin expansion, trampoline/profiling/thunk emission, indirect-branch hardening, call emission, prologue/reorg optimization, scheduler scoring, loop-unroll tuning, command-line and function-specific target option handling, floating environment hooks, vector ABI/vectorizer hooks, excess precision hooks, `rawmemchr` vector expansion, ASan shadow offset, and indirect thunk function output.

The requested range begins after the start of the address-printing helper and ends before `s390_code_end`, so some setup and final hook registration live outside this chunk. Many functions here are later connected to GCC target hooks by macro definitions after line 17960.

## APIs And Entry Points

Externally visible or target-hook-facing functions in this chunk include:

- `print_operand(FILE *, rtx, int)`: backend operand printer for S/390 asm templates.
- `s390_agen_dep_p(rtx_insn *, rtx_insn *)`: DFA scheduler dependency predicate for address-generation dependencies.
- `s390_output_pool_entry(rtx, machine_mode, unsigned int)` and `s390_const_int_pool_entry_p(rtx, HOST_WIDE_INT *)`: constant pool output/query helpers.
- `s390_return_addr_rtx(int, rtx)` and `s390_back_chain_rtx()`: return-address/backchain RTL helpers.
- `s390_load_got()`: returns an insn sequence for loading GOT register `%r12`.
- `make_pass_s390_early_mach(gcc::context *)`: constructs the early machine RTL pass.
- `s390_emit_prologue()` and `s390_emit_epilogue(bool)`: emit prologue and epilogue RTL.
- `s390_output_split_stack_data(...)`, `s390_expand_split_stack_prologue()`, `s390_live_on_entry(bitmap)`: split-stack support.
- `s390_can_use_simple_return_insn()` and `s390_can_use_return_insn()`: return-form predicates.
- ABI hooks/helpers: `s390_function_arg`, `s390_function_arg_advance`, `s390_return_in_memory`, `s390_function_value`, `s390_libcall_value`, `s390_build_builtin_va_list`, `s390_va_start`, `s390_gimplify_va_arg`.
- `s390_expand_tbegin(...)`: RTL expansion for hardware transaction begin/retry patterns.
- `s390_builtin_decl(unsigned, bool)`: target builtin decl lookup.
- `s390_function_profiler(FILE *, int)`: emits `_mcount`/`__fentry__` profiler calls and optional `__mcount_loc` entries.
- `s390_indirect_branch_via_thunk(...)` and `s390_indirect_branch_via_inline_thunk(rtx)`: emit hardened indirect branch forms.
- `s390_emit_call(...)`: central call-insn construction helper used by machine-description call expanders.
- Register/mode hooks: `s390_class_max_nregs`, `s390_hard_regno_rename_ok`, plus static hard-regno/mode predicates used by hooks.
- `s390_valid_target_attribute_tree(...)`, `s390_activate_target_options(tree)`: target attribute/context APIs when `S390_USE_TARGET_ATTRIBUTE` is enabled.
- `s390_rawmemchr(machine_mode, rtx, rtx, rtx)`: vectorized `rawmemchr` RTL expansion.

Important static helpers include:

- Operand/scheduling: `s390_assemble_integer`, `reg_used_in_mem_p`, `addr_generation_dependency_p`, `s390_adjust_priority`, `s390_issue_rate`, `s390_first_cycle_multipass_dfa_lookahead`.
- Literal pools: `annotate_constant_pool_refs_1`, `find_constant_pool_ref_1`, `replace_constant_pool_ref_1`, `s390_alloc_pool`, `s390_start_pool`, `s390_end_pool`, `s390_add_constant`, `s390_find_constant`, `s390_execute_label`, `s390_dump_pool`, `s390_mainpool_start`, `s390_mainpool_finish`, `s390_chunkify_start`, `s390_chunkify_finish`.
- Frame/register layout: `s390_regs_ever_clobbered`, `s390_register_info_*`, `s390_frame_info`, `s390_init_frame_layout`, `save_fpr`, `restore_fpr`, `save_gprs`, `restore_gprs`, `s390_save_gprs_to_fprs`, `s390_restore_gprs_from_fprs`.
- Prologue/reorg optimization: `s390_optimize_nonescaping_tx`, `s390_optimize_prologue`, `s390_fix_long_loop_prediction`, `s390_z10_optimize_cmp`, `s390_adjust_loops`, `s390_reorg`.
- Scheduling: `s390_z10_prevent_earlyload_conflicts`, `s390_get_sched_attrmask`, `s390_get_unit_mask`, `s390_sched_score`, `s390_sched_reorder`, `s390_sched_variable_issue`, `s390_sched_init`.
- Options/attributes: `s390_option_override_internal`, `s390_option_override`, `s390_valid_target_attribute_inner_p`, `s390_valid_target_attribute_p`, `s390_can_inline_p`, `s390_indirect_branch_settings`, `s390_set_current_function`.

## Operand Printing And Assembler Output

The opening address printer fragment relies on `s390_decompose_address` to print displacement, index, and base forms, while rejecting invalid base/index registers. `print_operand` then handles S/390 asm-template modifiers:

- Condition and branch modifiers use `s390_branch_condition_mnemonic` and direct RTL code tests.
- TLS suffix modifier `J` recognizes raw `SYMBOL_REF`, `UNSPEC_TLSGD`, and `UNSPEC_TLSLDM`, using `get_some_local_dynamic_name` for local dynamic TLS.
- Address modifiers `O`, `R`, `S`, and `Y` decompose memory/address operands and enforce base-only or no-index forms.
- Vector immediate modifiers `p`, `q`, and `r` delegate validation to earlier chunk helpers `s390_constant_via_vrepi_p`, `s390_constant_via_vgm_p`, and `s390_constant_via_vgbm_p`.
- Register printing distinguishes vector register spelling (`%vN`) from floating-point register spelling depending on mode, register class, and modifier `v`.
- Integer constant modifiers mask or sign-extend byte/halfword/word values, select nonzero halfword/word parts via `s390_extract_part`, or extract contiguous bitmask start/end positions via `s390_contiguous_bitmask_p`.
- `CONST_WIDE_INT` supports byte/halfword modifiers and unmodified `_BitInt` constants in asm statements.

`s390_assemble_integer` works around older GAS decimal parsing by printing aligned 8-byte negative `CONST_INT` values below `INT_MIN` as hex `.quad`; otherwise it delegates to `default_assemble_integer`.

Risks here are mostly operand contract risks: invalid modifiers intentionally call `output_operand_lossage`, and several paths assert after assuming predicates from constraints. The `N` and `M` modifiers adjust register numbers or memory addresses for second words without independently validating register-pair availability.

## Scheduler Dependencies And Basic Issue Hooks

`reg_used_in_mem_p` recursively scans RTL to determine whether a register participates in address generation for `MEM` operands or PC-setting branch sources. `addr_generation_dependency_p` uses it to classify dependencies for `TYPE_LA` and `ATYPE_AGEN` instructions, stripping `STRICT_LOW_PART` and `SUBREG` wrappers on destinations. `s390_agen_dep_p` applies that logic to single `SET` patterns and each `PARALLEL` element.

`s390_adjust_priority` raises store scheduling priority for post-z900 processors, especially floating stores. `s390_issue_rate` reports legacy issue rates for z990/z9/z196 and returns 1 for zEC12 and later because later group-dispatch constraints are modeled in `s390_sched_reorder`. `s390_first_cycle_multipass_dfa_lookahead` returns a fixed lookahead of 4.

These helpers depend on machine-description attributes such as `type`, `atype`, and processor tuning enums defined outside this chunk.

## Literal Pool Annotation And Emission

This chunk implements the backend's late literal pool pipeline.

Annotation phase:

- `annotate_constant_pool_refs_1` rewrites constant-pool `SYMBOL_REF` uses inside `MEM` addresses or load-address `SET` sources into `UNSPEC_LTREF(sym, base_reg)`, preserving constant addends.
- Relative-long instructions are skipped by `annotate_constant_pool_refs` because they do not need the pool base register.
- `find_constant_pool_ref_1` later finds annotated pool symbols, asserting an instruction references at most one distinct pool symbol.
- `replace_constant_pool_ref_1` replaces `UNSPEC_LTREF` nodes with `base_reg + pool_offset`, preserving explicit addends.

Pool data structures:

- `constant_modes[]` orders modes from widest/highest-alignment requirements to smallest, including scalar float/int, decimal float, and vector modes.
- `struct constant` records a pooled RTL value and generated label.
- `struct constant_pool` records the covered instruction bitmap, placeholder pool insn, emit point, constants by mode, execute-template entries, base label, and total byte size.

Pool construction and output:

- `s390_add_constant` deduplicates constants within a mode bucket and grows `pool->size`.
- `s390_dump_pool` emits section switch markers, alignment, the pool base label, constants as `UNSPECV_POOL_ENTRY` pseudo-insns, execute templates, section end, barrier, and removes the placeholder pool insn.
- `s390_mainpool_start` scans all insns for the `UNSPECV_MAIN_POOL` placeholder and annotated references. It collects a single main pool when size is below 4096 bytes; otherwise it removes the placeholder and returns `NULL` to force chunkification.
- `s390_mainpool_finish` emits a `main_base_64` load, appends a final pool placeholder, dumps the pool, then rewrites all annotated references to final pool-relative offsets.
- `s390_chunkify_start` splits large pools into chunks between `S390_POOL_CHUNK_MIN` and `S390_POOL_CHUNK_MAX`, tracks which insns and labels belong to each chunk, marks "far labels" reached across chunks, and inserts base-register reloads at chunk starts and far labels.
- `s390_chunkify_finish` rewrites references per chunk, dumps every pool, and frees pool memory.

Execute support:

- `s390_execute_label` extracts a template label from execute-style `PARALLEL` patterns.
- `s390_execute_target` copies the execute target template out of the original instruction.
- `s390_cannot_copy_insn_p` prevents duplicating execute insns with unique labels.
- `s390_reorg` later emits out-of-pool execute target insns for execute labels not handled inside pool chunks.

Risks and invariants:

- The finder asserts one annotated literal-pool symbol per instruction; any future pattern with two distinct pool constants would fail late.
- Chunkification relies on accurate `INSN_ADDRESSES`, so `shorten_branches` and `init_insn_lengths` are deliberately sequenced.
- Far-label detection must conservatively handle preserved/named labels and table jumps; missed labels could leave the base register pointing to the wrong chunk after cross-chunk control flow.
- Pool offsets use label differences and mode-size accumulation; mode ordering and alignment are coupled to `s390_output_pool_entry`.

## Constant Pool Query And Return Address Helpers

`s390_output_pool_entry` recursively emits constants by mode class. Floats use `assemble_real`, integers use `assemble_integer` and mark symbol refs used, and vector constants are recursively emitted element by element with first-element alignment and inner-mode bit alignment after that.

`s390_const_int_pool_entry_p` recognizes integer `MEM`s addressed either through `UNSPEC_LTREF` or direct constant-pool `SYMBOL_REF`, verifies the pool mode is an integer mode at least as wide as the memory mode, optionally simplifies to a smaller subreg, and returns the integer value.

`s390_return_addr_rtx` returns the current frame's hard initial return register for `count == 0`. For older frames it requires `TARGET_BACKCHAIN` and computes the return address slot differently for packed vs non-packed stack layouts. `s390_back_chain_rtx` returns the backchain memory slot and asserts backchains are enabled.

## Register Save Analysis And Frame Layout

`s390_regs_ever_clobbered` computes hard registers that must be treated as clobbered after reload, rather than trusting only `regs_ever_live`. It:

- Treats all call-used regs as clobbered in non-leaf functions.
- Marks EH return data regs for `eh_return` or landing pads.
- Marks all call-saved regs for nonlocal goto/unwind setup.
- Walks every insn and calls `note_stores`, while ignoring frame-related epilogue restores after epilogue completion.

`s390_register_info` builds `cfun->machine->frame_layout` save decisions before epilogue completion. It marks FPRs, special GPRs (`r12` GOT/split-stack temp, base reg, hard frame pointer, return reg, stack pointer), call-saved GPR stack slots, argument FPR/GPR saves for stdarg or `-mpreserve-args`, and optional GPR-to-FPR save slots for z10 hard-float leaf functions. `s390_optimize_register_info` recomputes this after epilogue completion so `s390_optimize_prologue` can remove unnecessary saves/restores.

`s390_frame_info` computes offsets and total frame size. It handles:

- Fixed stack layout vs packed stack layout.
- Packed stack with backchain, which requires soft-float and forces a stack-pointer save slot to keep the backchain-to-return-address distance stable.
- Varargs FPR save area constraints, including a fixed distance from GPR save area to FPRs.
- High FPR save area, outgoing args for non-leaf functions, local variables, `STACK_POINTER_OFFSET`, backchain offset, and final stack-boundary alignment.

`s390_init_frame_layout` loops until frame size stabilizes. It predicts base-register need from constant-pool usage or too-large frame offsets, selects a leaf call-clobbered base register when possible, then recomputes register info and frame info.

Risks:

- Many pieces assume contiguous GPR save slots and hardcoded ABI register numbering (`r2`-`r6`, `r14`, `r15`, FPR offsets).
- Packed-stack, backchain, hard-float, varargs, and split-stack interactions are highly constrained and enforced partly by option validation.
- GPR-to-FPR save optimization is valid only for z10 hard-float leaf functions and is undone if it cannot replace all relevant stack saves.

## Prologue, Epilogue, And Stack Probing

`s390_prologue_plus_offset` emits the best available `target = reg + offset` sequence for prologue use. It chooses moves, load-address forms, immediate adds, or literal-pool loads; annotates pool references; adds frame-related notes; and adds `REG_STACK_CHECK` for stack-clash stack-pointer adjustments.

`allocate_stack_space` handles stack allocation and stack-clash probes. If stack-clash protection is enabled it decides between no probe, unrolled page probes, or a runtime probe loop based on frame size, probe interval, guard size, and `MIN_UNROLL_PROBES`. It returns whether the temp register was clobbered so the caller can reconstruct or preserve the incoming stack pointer for backchain/high-FPR work.

`s390_emit_prologue`:

- Selects a temporary register (`r14`, `r12`, or `r1`) based on leaf status, split-stack varargs, and TPF profiling constraints.
- Tracks the nearest known stack probe/reference.
- Saves GPRs, emits a main-pool placeholder if a base register is used, saves argument/call-saved FPRs, handles packed-stack high-FPR partial saves, records stack usage, emits optional `-mstack-size`/`-mstack-guard` traps and warnings, allocates stack with probes, writes backchain, saves high FPRs after stack adjustment, sets the hard frame pointer, loads GOT, and emits TPF profiling prologue code.

`s390_emit_epilogue`:

- Emits TPF profiling epilogue code when needed.
- Chooses stack or frame pointer for restores and adjusts it if the save area is out of displacement range.
- Restores high or 31-bit call-saved FPRs, restores GPRs, preserves global registers by writing them back to their save slots, optionally preloads the return address on in-order machines, restores GPRs saved in FPRs, and emits either a return using a chosen return register or a plain return.

`save_gprs`, `restore_gprs`, `save_fpr`, and `restore_fpr` encode frame alias sets and CFI notes. They special-case varargs aliasing, `-mpreserve-args` no-restore notes, multi-register store/load frame-related expressions, and global special-register exclusions.

## Early Machine Pass And Transaction Optimization

`pass_s390_early_mach::execute` runs before shrink-wrapping and prologue/epilogue generation. It:

- Calls `s390_optimize_nonescaping_tx` to remove FPR clobbers from provably nonescaping hardware transactions.
- Recomputes register/frame save info.
- Emits an entry `main_pool` marker if a base register is needed.
- Annotates all constant-pool references and rescans dataflow for every insn.

`s390_optimize_nonescaping_tx` is a conservative CFG analysis for a single `tbegin`/`tend` region. It requires simple basic-block structure and a recognizable raw-CC conditional split for CC0 success. If the `tend` post-dominates the transaction-success path, it rewrites the `tbegin` `PARALLEL` to drop FPR clobbers and rescans the insn.

The transaction optimization intentionally gives up for multiple transactions, complex CC flow, CC copied to GPRs, missing tend, or unsupported block shapes.

## Register Classes, Modes, And Elimination

`s390_hard_regno_mode_ok` encodes register-class legality for GPRs, FPRs, vector registers, CC registers, access registers, and frame registers. It accounts for vector facility availability, VXE scalar float support, pair requirements, z/Architecture restrictions for 128-bit modes, and access-register width.

`s390_class_max_nregs` computes the number of registers needed by class and mode. FPR/vector classes use 16-byte registers with VX and 8-byte otherwise, but force 128-bit scalar floats and complex floats into register pairs in cases where instruction support or ABI representation requires that.

`s390_can_change_mode_class` prevents unsafe mode changes in vector/access registers, especially between FPR-pair and VR 128-bit representations and size-changing subregs in VRs.

`s390_can_eliminate` and `s390_initial_elimination_offset` drive frame/arg/return-address/base-register eliminations. The base register is handled specially through a self-elimination rule: if the function needs the base register, elimination is denied so reload keeps it free. Return-address-pointer elimination is only allowed when the return address save area is known to exist.

`s390_hard_regno_rename_ok` and `s390_hard_regno_scratch_ok` prevent register renaming/peephole scratch use of a chosen base register or unsaved call-saved GPRs. `s390_hard_regno_call_part_clobbered` models 31-bit ABI partial clobbering in z/Architecture mode and vector upper-half clobbers.

## Split Stack

Split-stack support emits a rodata parameter block and a special prologue before the regular function prologue.

- `s390_output_split_stack_data` writes frame size, outgoing args size, and the offset from the parameter block to the return label.
- `s390_expand_split_stack_prologue` computes frame and args size, loads the thread pointer into `%r1`, compares available split-stack guard space when possible, materializes the parameter-block base in `%r1`, emits either conditional or unconditional `__morestack` call patterns, marks unlikely branches, and handles varargs by setting `%r1` to the varargs overflow pointer when no morestack call is needed.
- `s390_live_on_entry` marks `%r1` live when split-stack varargs setup uses it before normal dataflow would see it.

This logic depends on fixed TCB offsets (`0x38` for 64-bit, `0x20` for 31-bit), `__morestack` calling conventions, and machine-description split-stack patterns.

## ABI Argument, Return, And Varargs Handling

Argument classification:

- `s390_invalid_arg_for_unprototyped_fn` rejects vector arguments to unprototyped calls under the VX ABI, except machine builtins and `__builtin_classify_type`.
- `s390_function_arg_size` derives byte size from type or mode.
- `s390_single_field_struct_p` recursively detects records with a single ABI-relevant field of a requested tree code. It emits psABI diagnostics for empty bases, `[[no_unique_address]]`, and zero-width bit-field cases.
- `s390_function_arg_vector`, `s390_function_arg_float`, and `s390_function_arg_integer` decide whether arguments use vector, FPR, or GPR slots.
- `s390_pass_by_reference` sends large aggregates, odd-sized aggregates, complex values, and non-VX vectors by reference.
- `s390_function_arg_advance` updates GPR/FPR/VR counters, with unnamed vector varargs treated as stack-passed.
- `s390_function_arg` maps arguments to `%r2`-`%r6`, FPRs starting at 16, vector arg regs starting at `FIRST_VEC_ARG_REGNO`, or 31-bit GPR pairs represented as `PARALLEL`.
- `s390_function_arg_padding` left-justifies stack vector arguments.

Return classification:

- `s390_return_in_memory` returns small integrals/pointers/scalars in regs, VX vectors up to 16 bytes in VRs, and aggregates/complex/non-VX vectors in memory.
- `s390_promote_function_mode` promotes small integral arguments/returns to `Pmode`.
- `s390_function_and_libcall_value` maps vector returns to the first vector arg register, scalar float returns to FPR0, small integer returns to `%r2`, and 31-bit 64-bit returns to `%r2/%r3` pairs.

Varargs:

- `s390_build_builtin_va_list` defines `va_list[1]` as `struct __va_list_tag { long __gpr; long __fpr; void *__overflow_arg_area; void *__reg_save_area; }`.
- `s390_va_start` initializes GPR/FPR counters, optional split-stack varargs pointer, overflow area, and register save area. It uses `return_address_pointer_rtx` minus the return-register slot offset to find the save area.
- `s390_gimplify_va_arg` lowers `va_arg` to GIMPLE control flow that selects register-save area vs overflow area, increments counters, handles indirect aggregate passing, vector stack alignment, FPR offsets, and small-value stack-slot alignment.

ABI risks are concentrated in the shared register-count/offset constants. Varargs and `-mpreserve-args` must agree with prologue save placement and CFI/aliasing metadata.

## Calls, Thunks, Profiling, And Branch Hardening

`s390_emit_call` constructs direct, indirect, sibling, PLT31, TLS, and hardened indirect calls. It:

- Converts 31-bit PIC external direct calls to `UNSPEC_PLT31` when a normal call has a return-address register.
- Reverts illegal 31-bit PIC sibling symbol calls back to indirect calls if optimization propagated a `SYMBOL_REF`.
- Moves sibling indirect call targets to `SIBCALL_REGNUM`.
- Forces hardened indirect call targets into a GPR and adds a thunk scratch clobber on pre-z10.
- Builds `CALL`, optional result `SET`, return-register clobber, TLS `USE`, and thunk clobber as a `PARALLEL` when needed.
- Adds implicit `%r12` GOT usage for PLT31 and TLS calls.

`s390_function_ok_for_sibcall` rejects TPF profiling, 31-bit PIC nonlocal direct calls, pre-z10 hardened indirect sibling calls, and calls that would use call-saved argument registers unless they pass through the same incoming parameter register. `s390_call_saved_register_used` performs the argument walk for that last condition.

`s390_output_mi_thunk` emits C++ multiple-inheritance thunks directly as assembly. It adjusts `this` by `delta`, optionally applies vcall offset through the vtable, handles 64-bit vs 31-bit instruction forms, emits literal pools for large constants/targets, and handles PIC/nonlocal function targets without relying on PLT in cases where `%r12` is unavailable.

`s390_function_profiler` emits `_mcount` or `__fentry__` calls, optional NOP replacement, CFI save/restore for `%r14`, 31-bit PIC PLT handling, and optional `__mcount_loc` records.

Indirect branch hardening:

- `s390_indirect_branch_via_thunk` emits a call or jump to a thunk function selected by branch type and current function settings. It can label entries for branch tables and records required thunk registers in global masks for later emission.
- `s390_indirect_branch_via_inline_thunk` emits inline `ex`/`exrl` plus a speculation trap loop.
- `s390_output_indirect_thunk_function` creates hidden linkonce or text-section thunk functions. It emits CFI signal-frame metadata, `exrl` for z10 or `larl; ex` for pre-z10, a trap loop, and final `br %rN`, while temporarily forcing assembler machine/mode directives when needed.

The chunk ends before the code that consumes `indirect_branch_prez10thunk_mask` and `indirect_branch_z10thunk_mask`, so final thunk emission is a cross-chunk reference.

## Machine Reorg And Prologue Optimization

`s390_reorg` is the late machine-dependent reorganization pass. Its control flow is:

1. On z13 tuning, run `s390_adjust_loops` to insert `osc_break` for specific store/load loop hazards.
2. Split all remaining insns without CFG flow.
3. Build and emit literal pools, either as a main pool or chunkified pools.
4. Emit execute target templates for execute insns with labels.
5. Run `s390_optimize_prologue`.
6. For z10 and later, update branch lengths, fix long-loop prediction, and on z10 optimize compare operand ordering or insert NOPs for FP pipeline hazards.
7. Insert hotpatch NOPs after the function label and before the first active insn/label/barrier as requested by the `hotpatch` attribute/options.

`s390_optimize_prologue` recomputes final register-save needs, then removes or narrows frame-related GPR/FPR save and restore insns when the base/special registers are no longer needed. It handles GPR-to-FPR save moves, store-multiple/load-multiple patterns, single stores/loads, and prunes stale `REG_CFA_RESTORE` notes.

`s390_fix_long_loop_prediction` rewrites too-distant backward conditional branches by inverting the condition and adding an unconditional jump closer to the loop head, preserving jump labels. `s390_z10_optimize_cmp` swaps compare operands or inserts a NOP to avoid z10 compare-and-branch grouping conflicts involving complemented operand access.

## z13 Loop OSC And Scheduler State

`s390_adjust_loop_scan_osc` scans a small window at the latch and header of innermost loops for a store followed by a matching load whose address base/index register is modified in between. If found, `s390_adjust_loops` emits `gen_osc_break` before the latch jump. The scan is conservative and stops on intermediate stores, too many instructions, missing latch jumps, or complex loops.

`s390_z10_prevent_earlyload_conflicts` rearranges the scheduler ready list to avoid a precise z10 early-load distance between a floating arithmetic instruction and a floating load to the same register.

For zEC12 and later, scheduling uses group state:

- `s390_get_sched_attrmask` maps processor-specific machine-description attributes (`cracked`, `expanded`, `endgroup`, `groupalone`, `groupoftwo`) to generic masks.
- `s390_get_unit_mask` maps z13-z17 unit attributes to LSU/FXA/FXB/VFU unit masks.
- `s390_sched_score` scores ready insns based on current group slot, group-of-two state, unit mix distance, side, and long-running FXD/FPD latency pressure.
- `s390_sched_reorder` selects the highest-score ready insn and moves it to the issue position.
- `s390_sched_variable_issue` updates group state, side, long-running latency counters, and unit distance counters after issuing an insn.
- `s390_sched_init` resets scheduler state at region start.

The scheduler assumes machine-description attributes are complete for each tuned processor; missing or inconsistent attributes would mis-score or hit `gcc_unreachable`.

## Option Override, Target Attributes, And Inlining

`s390_option_override_internal` normalizes and validates target options:

- Defaults z/Architecture mode based on ABI, defaults `-march` to z900, and defaults tune to arch.
- Validates 64-bit vs ESA mode and rejects unsupported indirect-branch combinations.
- Propagates umbrella indirect-branch/function-return settings to specific call/jump/reg/mem settings.
- Auto-enables HTM, VX, and hard DFP when available and not explicitly disabled, while validating soft-float conflicts.
- Rejects invalid backchain/packed-stack/hard-float combinations and invalid stack guard/size settings.
- Trims stack-clash probe interval when it cannot fit a displacement.
- Sets long-double defaults, unroll/cache/prefetch/scheduler params, vector partial usage, function alignment, and `-mfentry` constraints.

`s390_option_override` parses deferred `-mhotpatch=n,m`, installs `init_machine_status`, initializes default/current target option nodes, enables loop prefetching when profitable, validates `-mno-pic-data-is-text-relative`, and adjusts TPF DWARF defaults.

Target attributes:

- `s390_valid_target_attribute_inner_p` parses comma-separated `target("...")` strings and pragma options, supporting `arch=`, `tune=`, stack/branch/warning integers, feature flags, boolean options, and `zvector` only as pragma.
- `s390_valid_target_attribute_tree` merges option-set bits, reruns option override, and builds a target option node.
- `s390_valid_target_attribute_p` applies per-function target and optimization nodes, treating `target("default")` specially.
- `s390_can_inline_p` rejects unsafe cross-target inlining based on ABI-affecting masks, callee-required HTM, arch/tune ordering, and special always-inline allowances.
- `s390_activate_target_options` and `s390_set_current_function` restore target globals as functions change and refresh per-function indirect-branch settings.

`s390_indirect_branch_settings` copies command-line indirect-branch/function-return defaults into `cfun->machine` and lets function attributes override jump/call/reg/mem settings.

Cross-chunk dependency: the actual option variables, masks, processor tables, deferred option collection, and final target hook assignments are defined outside or after this range.

## Vector, Floating Environment, And Miscellaneous Hooks

`s390_atomic_assign_expand_fenv` builds trees for atomic floating-environment hold, clear, and update using S/390 `efpc`/`sfpc` builtins and `__atomic_feraiseexcept`, masking exception, flag, and DXC fields in the FPC.

Vector hooks:

- `s390_preferred_simd_mode` selects V4SF for VXE single-float vectors and VX modes for DF/DI/SI/HI/QI, otherwise word mode.
- `s390_support_vector_misalignment` allows all VX vector misalignment, else delegates to the default hook.
- `s390_vector_alignment` enforces VX ABI vector alignment to user alignment, type size below biggest alignment, or biggest alignment.
- `s390_constant_alignment` raises constant alignment to at least 16 bits for LARL/even-address requirements.
- `s390_asm_file_end` checks public variable/function types for vector ABI usage and emits GNU attribute 8 when needed, then emits exec-stack and split-stack file-end notes.
- `s390_invalid_binary_op` enforces zvector restrictions: no signed/unsigned mixing, no arithmetic on two vector bool operands, no bool operands for multiply/divide/compare, and no bool+floating vector plus/minus mixing.

Floating precision:

- With `ENABLE_S390_EXCESS_FLOAT_PRECISION`, `s390_excess_precision` preserves historical glibc behavior by promoting standard float evaluation to double while fast/implicit uses float.
- Otherwise it delegates to default behavior except `_Float16`, which remains `FLT_EVAL_METHOD_PROMOTE_TO_FLOAT16` because S/390 lacks hardware `_Float16`.

`s390_rawmemchr` emits a vectorized raw memory search. It duplicates the pattern into a vector, handles an initial alignment-limited block with `vlbb`/`lcbb`, aligns the address to 16 bytes, loops over aligned vector loads using `vec_vfees`, uses raw-CC jumps with branch probabilities, extracts the match offset from the vector result, and computes `dst = addr + offset`.

`s390_asan_shadow_offset` returns `1 << 52` for 64-bit and `0x20000000` for 31-bit.

## State And Global Effects

This chunk reads and mutates substantial backend state:

- `cfun->machine`: base register, frame layout, split-stack varargs pointer, transaction flag, landing pad flag, and indirect-branch settings.
- `cfun_frame_layout`: GPR/FPR save slots, offsets, frame size, backchain offset, high-FPR count, return-address save state.
- Global scheduler state: `last_scheduled_insn`, `last_scheduled_unit_distance`, `fxd_longrunning`, `fpd_longrunning`, and `sched_state`.
- Global thunk state: `indirect_branch_prez10thunk_mask`, `indirect_branch_z10thunk_mask`, and indirect branch table label counters.
- Option state: `global_options`, `global_options_set`, target option nodes/globals, `s390_previous_fndecl`, and many target flags/params.
- Assembler output state: `asm_out_file`, current sections, current function decl/cfun during artificial thunk emission.
- Dataflow and CFG state through `df_insn_rescan`, `df_analyze`, `df_finish_pass`, dominance info, loop optimizer setup/finalization, and branch shortening.

Because this is backend code, many functions intentionally modify the RTL stream, instruction addresses, notes, labels, sections, or target-global state as their primary effect.

## Dependencies

Visible dependencies include:

- GCC RTL/tree APIs: `rtx`, `rtx_insn`, `tree`, `gimple_seq`, `emit_insn`, `emit_call_insn`, `gen_rtx_*`, `PATTERN`, `SET_SRC`, `SET_DEST`, `REG_NOTES`, `CALL_INSN_FUNCTION_USAGE`, `build*`, `fold_build*`, `gimplify_*`.
- GCC CFG/dataflow/scheduler APIs: basic block iteration, loops, dominance, `df_*`, ready-list hooks, insn attributes, branch shortening, insn lengths.
- S/390 machine-description generators and attributes: `gen_*` patterns for prologue, pool, stack probe, split-stack, vector/string ops, transactions, calls, NOPs, reload base, GOT load, `get_attr_*`.
- Earlier S/390 helpers from other chunks: address decomposition, condition-code selection, branch mnemonic/mask helpers, constant immediate predicates, TLS helpers, vector ABI type checking, hotpatch attribute parsing, processor tables/costs, option variables, and target macros.
- Assembler/section APIs: `output_asm_insn`, `ASM_OUTPUT_LABEL`, `ASM_DECLARE_FUNCTION_NAME`, `assemble_*`, named sections, GNU attributes, CFI directives.

## Risks And Edge Cases

- Literal pool rewriting is late, address-sensitive, and assertion-heavy; multiple pool symbols in one insn or missed far-label paths can break code generation.
- Frame layout is iterative and coupled to base-register prediction; changes in frame size can change register saves and vice versa.
- Varargs offsets depend on prologue save layout and hardcoded ABI register slots. Any VX ABI or packed-stack change must update prologue, `va_start`, and `va_arg` together.
- CFI notes are manually constructed for save/restore, preserved arguments, GPR-to-FPR saves, and optimized prologue rewrites; missed notes can produce bad unwind info.
- Split-stack relies on fixed TCB offsets and `__morestack` conventions not visible in this chunk.
- Direct assembly emission in profiling, MI thunks, and indirect thunks must stay synchronized with assembler feature availability and PIC/GOT assumptions.
- Scheduler heuristics depend on processor-specific attributes for zEC12-z17 and contain several `gcc_unreachable` defaults.
- `s390_option_override_internal` mutates global parameters such as stack-clash probe interval and vectorization defaults; target-attribute restoration must preserve these correctly across functions.
- `s390_rawmemchr` assumes vector string instructions and exact vector result layout; mode conversion and 31-bit vs 64-bit offset extraction are target-specific.

## Unresolved Cross-Chunk References

- The beginning of the address-printing function before line 8899 is outside this chunk.
- Core address, condition-code, constant, TLS, vector ABI, and builtin setup helpers are defined earlier in `s390.cc`.
- Machine-description pattern definitions (`gen_*`) and attributes (`get_attr_*`) live in S/390 `.md` files outside this source chunk.
- Final target-hook macro bindings, including hooks for many static functions here, occur after line 17960.
- `s390_code_end`, which likely emits the indirect thunk functions requested through the thunk masks, starts after this chunk.
- Global option variables, processor enums/tables, register numbers, ABI constants, and many target macros are declared earlier or in included S/390/GCC headers.
