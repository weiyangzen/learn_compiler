# Research: sources/gcc/gcc/config/pa/pa.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_85c87ad8fe89_0001: lines 1-8827
- chunk_577ef3b6f93e_0002: lines 8828-11368

## Synthesized Findings

### chunk_85c87ad8fe89_0001 lines 1-8827

# Chunk Research: chunk_85c87ad8fe89_0001

Source path: `sources/gcc/gcc/config/pa/pa.cc`  
Line range: 1-8827

## Scope

This chunk covers the first 8,827 lines of GCC's PA-RISC/HPPA target implementation. It includes target hook registration, option handling, builtin registration and expansion, PIC/TLS address lowering, address and RTL cost hooks, move emission, constant and block operation output, assembler operand printing, frame layout and prologue/epilogue expansion, profiling, return-address support, scheduling cost hooks, branch and call output, millicode calls, secondary reloads, varargs, symbol encoding, and the beginning of C++ MI thunk output.

The chunk ends in the middle of `pa_asm_output_mi_thunk`, immediately after the SOM PIC public-function thunk case emits the delta adjustment at line 8827. The remaining thunk cases, thunk cleanup, and any final `last_address`/`total_code_bytes` accounting are outside this chunk.

## APIs And Entry Points

The file installs many PA target hooks into `targetm` via `#undef/#define TARGET_*` mappings before `struct gcc_target targetm = TARGET_INITIALIZER`. Hook implementations fully or partly visible in this chunk include:

- Option and setup hooks: `pa_option_override`, `fix_range`, `pa_init_machine_status`.
- Assembly hooks: `pa_assemble_integer`, `pa_output_function_epilogue`, `pa_print_operand_punct_valid_p`, `pa_asm_output_mi_thunk` beginning, `pa_file_end` only forward-declared here, and several file-start helpers.
- Value/calling hooks declared here but mostly implemented after this chunk: `pa_function_value`, `pa_libcall_value`, `pa_function_arg`, `pa_function_arg_advance`, `pa_arg_partial_bytes`, `pa_function_arg_boundary`, `pa_struct_value_rtx`, `pa_return_in_memory`.
- Address and constant hooks: `hppa_legitimize_address`, `pa_cannot_force_const_mem`; `pa_legitimate_constant_p` and `pa_legitimate_address_p` are declared but implemented after this chunk.
- Cost/scheduler hooks: `hppa_register_move_cost`, `hppa_address_cost`, `hppa_rtx_costs`, `pa_adjust_cost`, `pa_issue_rate`, `pa_adjust_insn_length`.
- Builtin hooks: `pa_init_builtins`, `pa_expand_builtin`, `pa_builtin_decl`, `hppa_builtin_saveregs`, `hppa_va_start`, `hppa_gimplify_va_arg_expr`, `pa_scalar_mode_supported_p`.
- Reload/register hooks: `pa_secondary_reload`, `pa_secondary_memory_needed`, `pa_extra_live_on_entry`.
- ABI and frame helpers exported to generated patterns or macros: `pa_compute_frame_size`, `pa_output_function_label`, `pa_expand_prologue`, `pa_expand_epilogue`, `pa_can_use_return_insn`, `hppa_pic_save_rtx`, `hppa_profile_hook`, `pa_return_addr_rtx`, `pa_eh_return_handler_rtx`.
- Output helpers used by machine descriptions: `pa_emit_move_sequence`, `pa_singlemove_string`, `pa_output_move_double`, `pa_output_fp_move_double`, `pa_output_block_move`, `pa_output_block_clear`, `pa_output_and`, `pa_output_64bit_and`, `pa_output_ior`, `pa_output_64bit_ior`, `pa_output_ascii`, `pa_print_operand`, `pa_output_global_address`, `pa_output_mul_insn`, `pa_emit_hpdiv_const`, `pa_output_div_insn`, `pa_output_mod_insn`, `pa_output_arg_descriptor`, branch helpers, call helpers, and label encoding helpers.

The opening `pa_fpstore_bypass_p` is a scheduler bypass predicate: it recognizes FP store/load-store insns and allows bypassing when the stored mode size matches the producing insn's source mode size.

## Control Flow

Target initialization starts with `pa_option_override`. It consumes deferred `-mfixed-range=` options, marks requested registers fixed, forces soft-float if all FP registers are fixed, rejects incompatible PIC modes, disables unsupported debug/partitioning/stack-protector behavior, normalizes PIC/PIE settings, adjusts assembler integer op availability, and assigns `init_machine_status`.

Builtin flow is split between FPU builtins and HPUX long-double support. `pa_init_builtins` registers FPSR accessors when hardware FP is enabled, maps HPUX finite names, and registers `__float128`/quad helper builtins when `HPUX_LONG_DOUBLE_LIBRARY` is active. `pa_expand_builtin` either emits generated insns for FPSR access, delegates quad library builtins to `expand_call`, or materializes infinity constants from the constant pool.

Address lowering flows through `hppa_legitimize_address`. It first canonicalizes indexed address register order for space-register targets, handles TLS references through `legitimize_tls_address`, and handles PIC through `legitimize_pic_address`. PIC lowering emits DLT loads for data and function labels, forces function labels through memory/plabel paths, sets `crtl->uses_pic_offset_table`, marks pointer registers, and adds `REG_EQUAL`/label notes where needed. TLS lowering supports global-dynamic, local-dynamic, initial-exec, and local-exec models using generated PA TLS patterns and `__tls_get_addr`. Non-PIC addressing then rewrites large `REG/SYMBOL + CONST` offsets, scaled index forms, and symbolic-plus-index expressions to better PA addressing sequences.

Move emission is centered on `pa_emit_move_sequence`. It breaks out unsupported indexed or large-offset memory addresses, handles reload substitutions, emits secondary reload sequences for FP loads/stores, constant-to-FP loads, and SAR loads, preserves `REG_POINTER` information for register copies and pointer-valued MEMs, lowers symbolic/PIC/TLS constants, splits large integer constants into `HIGH`/`LO_SUM`, `PLUS`, or 64-bit insertion sequences, and otherwise lets normal move expansion proceed.

Assembler output helpers translate RTL to PA assembly templates. Single and double moves choose `ldi`, `ldil`, `ldo`, `zdepi`, memory operations, or register copies; doubleword moves handle register-pair ordering, FP/GR transfers via stack slots, auto-inc/dec memory, indexed memory, and overlap hazards. Block move/clear helpers emit aligned unrolled loops with residual handling, while companion length calculators keep branch shortening estimates in bytes.

Frame control flow is handled by `pa_compute_frame_size`, `pa_expand_prologue`, and `pa_expand_epilogue`. Frame size calculation rounds locals, adds frame-pointer/filler space, EH return data slots, callee-saved GR/FP saves, outgoing args, frame marker space, and final stack alignment. The prologue saves RP, optionally creates a hard frame pointer, handles large frame adjustments with `%r1`, saves EH data and callee-saved registers, saves PIC register `%r19` for 32-bit PIC frames, and stores FP registers with unwind notes. The epilogue restores RP early when possible, restores saved registers, restores FP registers, blocks scheduling before stack deallocation, resets SP/FP, applies EH return stack adjustment, and leaves final return emission to patterns.

Branch output is delay-slot and length sensitive. `branch_to_delay_slot_p`, `branch_needs_nop_p`, and `use_skip_p` inspect nearby active insns and labels. `pa_output_cbranch`, `pa_output_bb`, `pa_output_bvb`, `pa_output_dbra`, and `pa_output_movb` choose short branches, nullified branches, skip forms, reversed conditions, and long branch fallback through `pa_output_lbranch`. Long branch output saves `%r1` in a frame-marker slot, materializes the destination by portable, PIC, or absolute sequence, branches, and restores `%r1` in the delay slot.

Call output is similarly length driven. `pa_attr_length_millicode_call`, `pa_output_millicode_call`, `pa_attr_length_call`, `pa_output_call`, `pa_attr_length_indirect_call`, and `pa_output_indirect_call` select direct PC-relative branches, absolute long branches, PIC PC-relative sequences, plabel-based indirect calls, inline `$$dyncall` sequences, and portable runtime forms. The call code accounts for delay slots, named sections, `total_code_bytes`, local binding, SOM/GAS limitations, 32-bit argument descriptors, FP argument relocation copies, PA 1.x space-register setup, PA 2.0 `bve`, and 64-bit function descriptors.

The chunk begins `pa_asm_output_mi_thunk`: it starts a thunk function, decides whether direct IA-relative branching is safe, handles 64-bit, portable-runtime, and SOM PIC public-function cases, and adjusts `this` in `%r26` by `delta`. The function continues in the next chunk.

## State And Data

Important persistent or per-function state visible in this chunk:

- `targetm`, initialized from target hook macros.
- SOM-only section pointers: `som_readonly_data_section`, `som_one_only_readonly_data_section`, `som_one_only_data_section`, `som_tm_clone_table_section`.
- Prologue/epilogue state: `gr_saved`, `fr_saved`, `rp_saved`, `actual_fsize`, `local_fsize`, `save_fregs`.
- Code-size tracking: `total_code_bytes` and `last_address`, used for long-call/thunk reachability decisions.
- Deferred plabel storage: `deferred_plabels` and `n_deferred_plabels`, populated by `pa_get_deferred_plabel` and emitted by `output_deferred_plabels`.
- Builtin tables: `pa_builtins` and `pa_builtins_icode`.
- TLS libfunc cache: `gen_tls_tga`.
- Profiling counter vector: `funcdef_nos`.
- Millicode import tracking: `imported`, `milli_names`, `div_milli`, and `pa_magic_milli`.
- In-thunk static counter `current_thunk_number`, visible at the start of `pa_asm_output_mi_thunk`.

Many helpers mutate operands passed by generated output patterns, for example converting constants into split halves, replacing zero with `%r0`, setting branch length operands, or rewriting condition RTX codes for reversed forms.

## Dependencies

This implementation depends heavily on GCC backend internals and generated PA machine-description artifacts:

- RTL, tree, GIMPLE, DF, reload/LRA, varasm, calls, expr, optabs, final output, branch shortening, and target hook APIs from the included GCC headers.
- PA target macros and predicates from PA headers and generated files, such as `TARGET_64BIT`, `TARGET_PA_20`, `TARGET_SOM`, `TARGET_GAS`, `TARGET_PORTABLE_RUNTIME`, `FUNCTION_ARG_REGNO_P`, `FP_REG_P`, `INT_14_BITS`, `VAL_14_BITS_P`, `PA_SYMBOL_REF_TLS_P`, `SYMBOL_REF_TLS_MODEL`, `read_only_operand`, `function_label_operand`, and address predicate macros.
- Generated insn patterns and attributes from `pa.md`, including many `gen_*` functions, `CODE_FOR_*` reload/builtin patterns, `get_attr_type`, `get_attr_length`, and `insn_default_latency`.
- PA runtime and assembler conventions: HP SOM spaces/subspaces, `.CALLINFO`, `.ENTRY`, `.EXIT`, `.PROCEND`, plabels, DLT/GOT selectors, `$global$`, `$$dyncall`, `_mcount`, `__tls_get_addr`, HP millicode routines (`$$mulI`, `$$divI`, `$$divU`, `$$remI`, `$$remU`, magic div variants), and HPUX quad floating-point library names.

## Risks And Invariants

- Length estimators must match emitted assembly. `pa_adjust_insn_length`, block move/clear length calculators, call length hooks, and branch output routines are tightly coupled; a mismatch can break branch shortening or delay-slot extraction.
- Prologue, epilogue, and `pa_compute_frame_size` must remain synchronized. Comments explicitly warn that frame rounding and layout changes must be made together. Incorrect synchronization affects unwind info, saved-register offsets, and stack safety.
- Frame notes are conditional on `DO_FRAME_NOTES` and manually attached to complex prologue insns. Missing or inaccurate `REG_FRAME_RELATED_EXPR` notes can break unwinding, especially EH return and FP register saves on 32-bit targets.
- `%r1`, `%r19`, `%r22`, `%r26`, `%r27`, `%r31`, `%r2`, and stack frame-marker slots are used as implicit scratch or ABI registers in many output sequences. Long branches and calls rely on these clobbers being valid for the selected ABI mode.
- PIC, SOM, GAS, PA 1.x/2.0, 32-bit/64-bit, portable runtime, and space-register combinations create many specialized paths. Several comments call out assembler/linker limitations and known workaround sequences.
- `pa_emit_move_sequence` and reload hooks rely on scratch-register mode coercion and on recognizing when address reloads must be forced through memory or `%r1`. Errors can produce invalid reloads or unsupported FP/SAR moves.
- Delay-slot handling is fragile: branch output may emit or delete delay-slot insns with `final_scan_insn` and `SET_INSN_DELETED`, insert nops for empty asm hazards, and use nullification. These paths depend on accurate `dbr_sequence_length`, active-insn scanning, and branch direction.
- Function label/plabel handling deliberately avoids assembler/linker arithmetic on plabels. Symbolic constants involving function labels are forced through memory in several paths; relaxing this invariant risks invalid relocations.
- `pa_output_global_address` performs HP-specific rounding for LR selectors and appends `-$global$` in non-PIC data-space references. Incorrect rounding can interact badly with HP optimizing linker transformations.
- Host integer width matters in 64-bit constant materialization and `compute_zdepdi_operands`; the code contains explicit `HOST_BITS_PER_WIDE_INT` handling.

## Unresolved Cross-Chunk References

The line range ends before `pa_asm_output_mi_thunk` completes. The next chunk must cover:

- Remaining thunk cases after the SOM PIC public-function path that starts before line 8827.
- Any thunk `nbytes`, `last_address`, `total_code_bytes`, label/plabel, and `assemble_end_function` handling.

Several functions declared in this chunk are implemented only after line 8827 and are therefore unresolved here, including:

- Reorg and combine support: `pa_reorg`, `pa_combine_instructions`, `pa_can_combine_p`, `forward_branch_p`, `pa_insn_refs_are_delayed`.
- Sibling-call and commutativity hooks: `pa_function_ok_for_sibcall`, `pa_commutative_p`.
- Constructor/destructor and BSS/common output helpers when enabled.
- Function return and argument ABI hooks: `pa_function_value`, `pa_libcall_value`, `pa_function_value_regno_p`, `pa_function_arg_advance`, `pa_function_arg`, `pa_function_arg_boundary`, `pa_arg_partial_bytes`, `pa_callee_copies`, `pa_function_arg_size`, `pa_return_in_memory`, `pa_struct_value_rtx`.
- Section/file-end hooks: `pa_som_asm_init_sections`, `pa_som_tm_clone_table_section`, `pa_select_section`, `pa_elf_select_rtx_section`, `pa_reloc_rw_mask`, `pa_globalize_label`, `pa_file_end`.
- Mode/register/address hooks: `pa_promote_function_mode`, `pa_can_change_mode_class`, `pa_modes_tieable_p`, `pa_hard_regno_nregs`, `pa_hard_regno_mode_ok`, `pa_starting_frame_offset`, `pa_legitimate_constant_p`, `pa_legitimate_address_p`, `pa_legitimize_reload_address`.
- Trampoline, delegitimization, elimination, conditional register usage, C mode suffix/floating-type, function section, atomic fenv, LRA, and frame-pointer hooks.



### chunk_577ef3b6f93e_0002 lines 8828-11368

# Chunk Research: chunk_577ef3b6f93e_0002

Source path: `sources/gcc/gcc/config/pa/pa.cc`  
Line range: 8828-11368

## Scope

This chunk covers the tail of PA-RISC target support in `pa.cc`. It begins in the middle of `pa_asm_output_mi_thunk`, then contains target hooks and helper routines for:

- C++ method thunk assembly emission and code-size accounting.
- Sibling-call eligibility and RTL commutativity policy.
- Fused floating-point multiply/add and multiply/sub operand validation.
- SOM/HP-UX assembler output for constructors, destructors, BSS/common/local storage, sections, exports, externals, and file-end records.
- Late PA-specific instruction combination and delayed-reference handling.
- ABI return values, function arguments, partial register/stack argument splitting, struct return, and callee-copy policy.
- Register mode compatibility, hard-register hooks, frame/argument pointer elimination, and conditional register availability.
- Trampoline templates and runtime trampoline initialization.
- Constant and address legitimacy, reload address repair, and address-vector output.
- Atomic floating-point environment expansion.
- LRA enablement and frame-pointer requirement.

The chunk ends at the generated-GC include `#include "gt-pa.h"`.

## APIs And Entry Points

Visible target hooks and externally referenced helpers:

- `pa_function_ok_for_sibcall(tree decl, tree exp)`: allows sibling calls only for 32-bit, non-portable-runtime calls to declarations that bind locally.
- `pa_commutative_p(const_rtx x, int outer_code)`: PA-specific commutativity predicate that blocks `PLUS` commutation in memory-address contexts unless space registers are equivalent.
- `pa_fmpyaddoperands(rtx *operands)` and `pa_fmpysuboperands(rtx *operands)`: validate six-operand fused floating-point instruction forms.
- `pa_asm_out_constructor(rtx symbol, int priority)` and `pa_asm_out_destructor(rtx symbol, int priority)`, under `!USE_COLLECT2`: encode non-function labels and delegate to default ctor/dtor section emitters.
- `pa_asm_output_aligned_bss(FILE *, const char *, unsigned HOST_WIDE_INT, unsigned int)`: emits an aligned uninitialized object into `bss_section`.
- `pa_asm_output_aligned_common(FILE *, const char *, unsigned HOST_WIDE_INT, unsigned int)`: emits SOM-compatible global common storage with alignment folded into `.comm` size.
- `pa_asm_output_aligned_local(FILE *, const char *, unsigned HOST_WIDE_INT, unsigned int)`: emits local uninitialized storage as aligned `.block` data.
- `pa_mem_shadd_constant_p(int)` and `pa_shadd_constant_p(int)`: small predicates for scaled/indexed add constants.
- `pa_output_parallel_movb(rtx *operands, rtx_insn *insn)` and `pa_output_parallel_addb(rtx *operands, rtx_insn *insn)`: output combined move/add plus branch instruction sequences.
- `pa_reorg(void)`: post-reload machine reorg hook; removes useless add-trapping instructions and combines insns for older PA processors.
- `pa_insn_refs_are_delayed(rtx_insn *insn)`: marks millicode argument references as delayed for reorg scheduling.
- `pa_promote_function_mode(...)`: promotes return values but not arguments.
- `pa_function_value(const_tree valtype, const_tree func, bool outgoing)`: returns the RTL location for function return values.
- `pa_libcall_value(machine_mode mode, const_rtx fun)`: returns libcall result register location.
- `pa_function_value_regno_p(unsigned int regno)`: recognizes return-value registers.
- `pa_function_arg_advance(cumulative_args_t, const function_arg_info &)`: advances `CUMULATIVE_ARGS`.
- `pa_function_arg(cumulative_args_t, const function_arg_info &)`: maps an argument to register RTL or `NULL_RTX` when stack passing is needed.
- `pa_function_arg_boundary(machine_mode, const_tree)`: returns word or double-word parameter alignment.
- `pa_arg_partial_bytes(cumulative_args_t, const function_arg_info &)`: reports the register-passed byte prefix for split PA64 arguments.
- `som_output_text_section_asm_op(const char *)`, `som_output_comdat_data_section_asm_op(const char *)`, `pa_som_asm_init_sections(void)`, and `pa_som_tm_clone_table_section(void)`: initialize and output SOM sections.
- `pa_select_section(tree exp, int reloc, unsigned HOST_WIDE_INT align)`: selects data/readonly/SOM COMDAT sections based on object constness and relocation requirements.
- `pa_elf_select_rtx_section(machine_mode, rtx, unsigned HOST_WIDE_INT)`: places eligible function plabel references in `.data.rel.ro.local`.
- `pa_reloc_rw_mask(void)`: computes relocation classes that require writable sections.
- `pa_globalize_label(FILE *, const char *)`: emits SOM `.EXPORT` directives for data labels.
- `pa_struct_value_rtx(tree, int)`: returns the hidden struct-value register.
- `pa_return_in_memory(const_tree type, const_tree fntype)`: decides aggregate return-in-memory threshold.
- `pa_hpux_asm_output_external(FILE *, tree, const char *)`, under `ASM_OUTPUT_EXTERNAL_REAL`: defers external-symbol import emission.
- `pa_file_end(void)`: emits deferred profile counters, plabels, referenced externals, and execute-stack metadata.
- `pa_can_change_mode_class(machine_mode, machine_mode, reg_class_t)` and `pa_modes_tieable_p(machine_mode, machine_mode)`: register allocator mode compatibility hooks.
- `pa_asm_trampoline_template(FILE *)`, `pa_trampoline_init(rtx, tree, rtx)`, and `pa_trampoline_adjust_address(rtx)`: nested-function trampoline support.
- `pa_delegitimize_address(rtx)`: removes PA-specific address wrapping for debug/analysis consumers.
- `pa_internal_arg_pointer(void)`, `pa_can_eliminate(int, int)`, `pa_initial_elimination_offset(int, int)`: argument/frame pointer handling.
- `pa_conditional_register_usage(void)`: marks FP and PIC registers fixed/call-used according to target options.
- `pa_c_mode_for_suffix(char)` and `pa_c_mode_for_floating_type(enum tree_index)`: long-double mode selection.
- `pa_function_section(tree, enum node_frequency, bool, bool)`: section selection for functions and nested functions.
- `pa_legitimate_constant_p(machine_mode, rtx)`: target constant legality filter.
- `pa_legitimate_address_p(machine_mode, rtx, bool, code_helper)`: target address legality filter.
- `pa_legitimize_reload_address(rtx, machine_mode, int, int, int)`: target reload-address transformation hook.
- `pa_output_addr_vec(rtx, rtx)` and `pa_output_addr_diff_vec(rtx, rtx)`: jump-table emission helpers.
- `pa_callee_copies(cumulative_args_t, const function_arg_info &)`: hidden-reference copy ownership hook.
- `pa_hard_regno_nregs(unsigned int, machine_mode)` and `pa_hard_regno_mode_ok(unsigned int, machine_mode)`: hard-register allocation hooks.
- `pa_starting_frame_offset(void)`: frame-layout hook returning an 8-byte reserved area.
- `pa_function_arg_size(machine_mode, const_tree)`: argument size in words with very-large-argument guard.
- `pa_atomic_assign_expand_fenv(tree *hold, tree *clear, tree *update)`: atomic floating-point environment expansion.
- `pa_use_lra_p(void)`: returns the `pa_lra_p` option/state.
- `pa_frame_pointer_required(void)`: requires a frame pointer for functions with nonlocal labels.

Local helpers in this chunk:

- `forward_branch_p(rtx_insn *insn)`: determines whether a jump target is after the branch.
- `pa_combine_instructions(void)`: scans for PA instruction pairs to combine.
- `pa_can_combine_p(...)`: recognition, constraint, and dependency safety check for candidate combinations.

## Control Flow

### Thunk Emission Tail

The chunk starts inside the no-virtual-call-offset branch of `pa_asm_output_mi_thunk`. The earlier part of the function initializes `xoperands`, starts function assembly, chooses whether `delta` fits a 14-bit displacement, and handles several branch variants before line 8828.

From line 8828 onward, the visible no-vcall cases are:

1. PIC sequence for non-SOM/public cases:
   - Build `xop` operands.
   - Use `pa_output_pic_pcrel_sequence` to load the target function address into `%r22`.
   - If `delta` is not 14-bit, emit high-part add into `%r26`.
   - Branch via `%r22`, using the branch delay slot to adjust `this` when possible.
   - Account for 20 or 24 bytes depending on `delta` encoding.
2. Non-PIC long/direct sequence:
   - Optionally emit `addil` for a wide `delta`.
   - Emit `ldil`/`be` through `%r22`.
   - Adjust `%r26` in the delay slot or after loading the low reloc part.

The visible vcall-offset branch first adjusts `this` by `delta`, then loads the vtable pointer and vcall offset value through `%r1` using 32-bit `ldw` or 64-bit `ldd` forms. It then chooses among:

- A direct short branch when long-call/stub-placement constraints allow it, with `addl %r1,%r26,%r26` in the delay slot.
- A PA64 or PIC PC-relative indirect branch using `pa_output_pic_pcrel_sequence`.
- A portable-runtime branch through `%r22`.
- A SOM PIC public-function sequence that avoids import stubs by loading a plabel-like entry through a generated `LTHN` label and branching with PA2.0 `bve`, space-register-free `be`, or `ldsid`/`mtsp` plus `be`.
- A non-PIC long branch via `ldil`/`be`.

After emitting the thunk, it calls `final_end_function()`, optionally emits a SOM PIC data label holding `.word P'%0`, increments `current_thunk_number`, rounds `nbytes` to `FUNCTION_BOUNDARY`, advances `last_address` with overflow saturation, updates `total_code_bytes`, and calls `assemble_end_function()`.

### Instruction Combination And Reorg

`pa_reorg` removes useless `add,tr` instructions and, for processors older than `PROCESSOR_8000`, invokes `pa_combine_instructions`.

`pa_combine_instructions` only runs at `optimize >= 2`. It creates a temporary two-element `PARALLEL` insn and scans all insns looking for anchors with `PA_COMBINE_TYPE_FMPY`, `PA_COMBINE_TYPE_FADDSUB`, or backward unconditional branches. For each anchor:

- It scans backward for a floating candidate, skipping notes and special `USE`/`CLOBBER` insns but stopping at non-regular insns.
- It attempts FMPY/FADDSUB pairing or branch plus add/move pairing.
- If no backward FP candidate is found, it scans forward for FMPY/FADDSUB pairing.
- It uses `pa_can_combine_p` to require recognition, valid constraints, and no intervening use/set hazards.
- On success, it emits a new `PARALLEL` insn or jump insn before the anchor, transfers `JUMP_LABEL` for branch combinations, deletes the anchor, emits a `USE` copy before the floater, and deletes the floater.

`pa_can_combine_p` builds a speculative `PARALLEL`, calls recognition and constraints, then checks that the floater destination is not used and its inputs are not set between the two insns.

### ABI Return And Argument Handling

`pa_promote_function_mode` delegates return-value promotion to `promote_mode` but leaves argument modes unchanged.

`pa_function_value` maps return values:

- Small aggregates/complex/vector values exactly one or two words wide return in `%r28`.
- PA64 aggregates up to 128 bits return as a `PARALLEL` in `%r28` and `%r29`, left-justified.
- 32-bit aggregates 5-8 bytes return as a one-element `PARALLEL` in `%r28/%r29` modeled as `DImode`, right-justified/zero-extended.
- Small integer and pointer returns use `word_mode`.
- Scalar float returns use `%fr4` (`reg 32`) unless soft-float or `TFmode`.
- Other returns use `%r28`.

`pa_function_arg` maps arguments differently for PA32 and PA64:

- It rejects end markers, zero/too-large arguments, and arguments that must be wholly on the stack.
- PA32 never splits arguments; PA64 may split through `pa_arg_partial_bytes`.
- PA64 uses GPRs `%r26` downward and FPRs from `%fr4` upward. Multiword arguments and aggregates align to even slots and are returned as `PARALLEL` locations in GPRs.
- PA32 chooses fixed GPR/FPR bases for multiword arguments depending on whether prior words were consumed; single-word arguments compute bases from `cum->words`.
- Unprototyped or selected indirect floating outgoing arguments can be passed in both FPR and GPR via a two-element `PARALLEL`.
- Soft-float, certain 32-bit indirect calls, non-floating types, and aggregate types use GPRs; remaining scalar float arguments use FPRs.

`pa_function_arg_advance` decrements the prototype argument count and advances `cum->words`, adding an alignment word for multiword typed arguments when needed. `pa_function_arg_boundary` returns `PARM_BOUNDARY` for single-word or unknown-size arguments and `MAX_PARM_BOUNDARY` otherwise. `pa_arg_partial_bytes` implements PA64 split arguments by returning the register-byte prefix when an aligned multiword arg crosses the eight-word register window.

### Section, Symbol, And File-End Flow

SOM section initialization creates unnamed section objects for `$TEXT$/$CODE$`, `$TEXT$/$LIT$`, one-only readonly data, one-only data, and optionally TM clone tables. It also points `readonly_data_section` at SOM readonly data and forces exception data into writable data.

`som_output_text_section_asm_op` emits GAS `.SPACE`/`.NSUBSPA` text directives, tracks `cfun->machine->in_nsubspa`, emits COMDAT subspaces for eligible one-only functions, and resets `in_section` when switching back for debugging output after a function.

`pa_select_section` sends readonly constant objects without problematic relocations to readonly sections, SOM non-weak one-only objects to one-only sections, and all other objects to `data_section`. `pa_reloc_rw_mask` defines which relocation bits force writable placement, depending on PIC/SOM/HP-UX mode.

`pa_file_end` outputs deferred profile counters, deferred plabels, only actually referenced deferred externals, frees `extern_symbols`, and emits execute-stack indication if required.

### Trampoline Flow

`pa_asm_trampoline_template` writes static trampoline instruction bytes:

- PA32 PA2.0 uses `mfia`, loads function/static-chain words, resolves plabels, branches with `bve`, and stores padding words.
- PA32 pre-PA2.0 uses branch-and-link to find the PC, optional dialect-specific dep instruction spelling, loads function/static-chain words, handles space registers, and branches through `%sr0`.
- PA64 emits initial plabel data words, uses `mfia`, loads the function descriptor/static link, and branches via `bve`.

`pa_trampoline_init` copies the template to the stack, writes function and chain values at ABI-specific offsets, creates the fat pointer/plabel fields, aligns the affected instruction range to cache lines, emits data-cache and instruction-cache flush instructions, and optionally calls `__enable_execute_stack`.

`pa_trampoline_adjust_address` changes the address used for PA32 trampolines to point at the plabel area rather than the code start.

### Address And Constant Legitimacy

`pa_legitimate_constant_p` rejects:

- Nonzero floating constants.
- `LABEL_REF` with old HP assembler/non-GAS.
- TLS-referenced constants.
- PA64 `CONST_DOUBLE`.
- PA64 pre-reload constants needing too many instructions and not accepted by `pa_cint_ok_for_move`.
- Function-label operands.

`pa_legitimate_address_p` accepts:

- Base registers and pre/post inc/dec base registers.
- `PLUS` of base plus small constant, 14-bit displacement under mode/reload restrictions, unscaled indexed registers, or scaled indexed registers.
- `LO_SUM` with a valid base register and either `UNSPEC` PIC DLT indirection, constants, or non-PIC symbolic operands under mode/reload restrictions.
- 5-bit absolute constants.

It deliberately canonicalizes base/index selection to cope with PA space-register semantics and lost `REG_POINTER` flags. Indexed forms are guarded by `TARGET_DISABLE_INDEXING`, mode predicates, register-class predicates, `borx_reg_operand`, reload state, and `REG_POINTER` where space registers are not equivalent.

`pa_legitimize_reload_address` targets `REG + CONST_INT` addresses under optimization. It rounds a large displacement up or down to a 14-bit-compatible base addition, aligns long floating/PA64 DImode displacements, pushes a reload for the new base, and returns a residual small-displacement address.

## State

Important local or static state in this chunk:

- `current_thunk_number` inside `pa_asm_output_mi_thunk`: unique label counter for SOM PIC thunk data labels.
- `nbytes` and `old_last_address` in `pa_asm_output_mi_thunk`: local accounting for generated thunk bytes and overflow detection.
- Global `last_address` and `total_code_bytes` are updated by thunk emission and read by branch-range/stub-placement decisions.
- `cfun->machine->in_nsubspa`: controls one-time SOM `.NSUBSPA` emission for a function and text-section reset behavior after function completion.
- `in_section`: reset by SOM text/comdat callbacks to force varasm to reselect sections correctly.
- `som_readonly_data_section`, `som_one_only_readonly_data_section`, `som_one_only_data_section`, and `som_tm_clone_table_section`: section pointers initialized by `pa_som_asm_init_sections`.
- `extern_symbols`: GC-managed vector of deferred external symbols, pushed by `pa_hpux_asm_output_external` and drained/freed by `pa_file_end`.
- `fixed_regs` and `call_used_regs`: mutated by `pa_conditional_register_usage` for old PA FP-register limitations, soft-float, and PIC.
- `pa_builtins`: read by `pa_atomic_assign_expand_fenv` for `__builtin_get_fpsr` and `__builtin_set_fpsr`.
- `pa_lra_p`: read by `pa_use_lra_p`.
- GCC global/current-function state used across hooks: `reload_completed`, `reload_in_progress`, `lra_in_progress`, `frame_pointer_needed`, `cfun`, `flag_pic`, `flag_tm`, `optimize`, target flags/macros, `asm_out_file`, and section globals.

## Dependencies

This chunk depends heavily on GCC middle-end and backend infrastructure:

- RTL constructors and accessors: `rtx`, `rtx_insn`, `gen_rtx_REG`, `gen_rtx_PLUS`, `gen_rtx_PARALLEL`, `gen_rtx_EXPR_LIST`, `gen_rtvec`, `gen_rtvec_v`, `copy_rtx`, `XEXP`, `XVECEXP`, `GET_CODE`, `GET_MODE`, `REG_P`, `CONST_INT`, `UNSPEC`, `LO_SUM`, `MEM`, `JUMP_LABEL`, and related predicates.
- GCC tree APIs: `tree`, `DECL_RTL`, `DECL_ASSEMBLER_NAME`, `DECL_SECTION_NAME`, `DECL_CONTEXT`, `DECL_ONE_ONLY`, `DECL_WEAK`, `DECL_COMDAT_GROUP`, `TREE_CODE`, `TREE_PUBLIC`, `TREE_READONLY`, `TREE_CONSTANT`, type predicates, and `int_size_in_bytes`.
- GCC varasm/section APIs: `assemble_start_function`, `final_start_function`, `final_end_function`, `assemble_end_function`, `switch_to_section`, `get_unnamed_section`, `get_named_section`, `output_section_asm_op`, `default_function_section`, `default_elf_select_rtx_section`, `ASM_OUTPUT_*`, and `targetm.asm_out.internal_label`.
- PA target predicates and macros from other parts of the port: `TARGET_64BIT`, `TARGET_SOM`, `TARGET_PORTABLE_RUNTIME`, `TARGET_GAS`, `TARGET_PA_20`, `TARGET_NO_SPACE_REGS`, `TARGET_SOFT_FLOAT`, `TARGET_CALLER_COPIES`, `TARGET_DISABLE_INDEXING`, `VAL_14_BITS_P`, `INT_5_BITS`, `INT14_OK_STRICT`, `base14_operand`, `borx_reg_operand`, `function_label_operand`, `symbolic_operand`, `MODE_OK_FOR_*_INDEXING_P`, `PA_HARD_REGNO_*`, register numbers, and ABI constants.
- PA helpers defined outside this chunk: `pa_output_pic_pcrel_sequence`, `remove_useless_addtr_insns`, `update_total_code_bytes`, `pa_compute_frame_size`, `pa_cint_ok_for_move`, `output_deferred_plabels`, `output_deferred_profile_counters`, `pa_encode_label`, and several generated `gen_*` instruction emitters.
- Machine description attributes and recognition: `get_attr_pa_combine_type`, `get_attr_type`, `get_attr_length`, `recog_memoized`, `extract_insn`, `constrain_operands`, `get_preferred_alternatives`, and `insn_default_length`.
- ABI definitions in `pa.h`, including `CUMULATIVE_ARGS`, `PA_STRUCT_VALUE_REGNUM`, `TRAMPOLINE_SIZE`, and `MIN_CACHELINE_SIZE`.
- Generated GC metadata at `gt-pa.h` for `GTY` state such as `extern_symbols`.

## Risks And Edge Cases

- The chunk begins mid-function. The thunk variables, initial no-vcall branch conditions, and first few emission cases are established before line 8828. A whole-function analysis must merge with the previous chunk.
- Thunk branch choice is sensitive to section equality, named-section availability, `last_address`, `total_code_bytes`, `MAX_PCREL17F_OFFSET`, PIC mode, SOM mode, public visibility, and PA64 linker behavior. Small condition changes can produce unreachable branches or import-stub paths that clobber ABI state.
- Thunk `nbytes` accounting is manual. Missing an emitted instruction in the count can corrupt `last_address` and later short-branch/stub-placement heuristics.
- The SOM PIC public-function thunk path emits data after `final_end_function` and uses `current_thunk_number` labels. Incorrect label numbering or section switching would break indirect thunk calls.
- `pa_combine_instructions` does raw RTL deletion/insertion after recognition. It assumes simple `SET` patterns for float/addmove candidates and relies on `USE` markers to preserve dependency information. Bad pairing could invalidate notes or scheduling assumptions.
- `pa_function_arg` and `pa_function_value` encode subtle PA32/PA64 ABI justification rules for aggregates. The PA32 5-8 byte aggregate cases are intentionally modeled as `DImode` `PARALLEL`s to counter normal big-endian padding behavior.
- Unprototyped floating arguments and indirect calls may require dual FPR/GPR passing. This depends on `cum->nargs_prototype`, `cum->incoming`, `cum->indirect`, assembler choice, and runtime ABI mode.
- `pa_function_arg_size` converts huge sizes to zero to avoid frame/unwind overflow. Callers treat zero as no register passing, so variable or pathological sizes need careful whole-ABI handling.
- SOM readonly-section selection must avoid relocations that HP-UX/SOM linkers reject. `pa_reloc_rw_mask` is therefore a correctness rule, not only an optimization.
- `pa_can_change_mode_class` forbids many FP-register mode changes because subword memory loads into FP registers and PA64 load-extension semantics are constrained. Relaxing it risks reload/LRA invalid hard-register allocations.
- Trampoline initialization writes executable stack code, plabel/fat-pointer data, and cache flushes at hard-coded offsets. Offsets must match both `TRAMPOLINE_SIZE` and `TRAMPOLINE_CODE_SIZE`; PA32 `pa_trampoline_adjust_address` uses offset 58 despite comments describing the plabel at offset 56, which likely reflects descriptor/address encoding details that need cross-file confirmation.
- `pa_atomic_assign_expand_fenv` reuses `get_fpsr_call` in multiple expression trees. Any tree-sharing or side-effect ordering assumptions should be checked against GCC atomic fenv expansion conventions.
- `pa_legitimate_address_p` allows some indexed addresses only after reload when `REG_POINTER` evidence is available. This is tied to known loss of `REG_POINTER` and PR114288; changes in reload/LRA behavior may alter what is safe.
- `pa_legitimize_reload_address` uses `long` for offsets derived from `HOST_WIDE_INT`; unusual host/target width combinations should be checked if this code is changed.
- `pa_frame_pointer_required` only checks nonlocal labels here. Other reasons for frame pointers are handled by generic GCC or other PA hooks; this function alone is not a complete frame-pointer policy.

## Unresolved Cross-Chunk References

- `pa_asm_output_mi_thunk` starts before this chunk at line 8658. The setup of `fnname`, `val_14`, `xoperands`, `current_thunk_number`, and the initial no-vcall branch cases must be read from the previous chunk for a complete thunk analysis.
- Helper definitions used here but not visible in this chunk include `remove_useless_addtr_insns`, `update_total_code_bytes`, `pa_output_pic_pcrel_sequence`, `pa_compute_frame_size`, `pa_cint_ok_for_move`, `pa_encode_label`, and deferred plabel/profile-counter emitters.
- Target hook macro bindings near the top of `pa.cc` determine which of these functions are installed as GCC hooks; those bindings are outside this chunk except for function bodies.
- Register numbers, ABI constants, `CUMULATIVE_ARGS`, trampoline sizes, cache-line size, and many target predicates/macros are defined in `pa.h`, generated headers, or machine descriptions outside this source slice.
- The machine-description patterns and attributes that recognize `PA_COMBINE_TYPE_FMPY`, `PA_COMBINE_TYPE_FADDSUB`, `PA_COMBINE_TYPE_UNCOND_BRANCH`, `PA_COMBINE_TYPE_ADDMOVE`, millicode `TYPE_MILLI`, and trampoline/cache-flush emitters are outside this chunk.
- The generated `gt-pa.h` include is visible at the end, but generated GC metadata content is not part of this source slice.

