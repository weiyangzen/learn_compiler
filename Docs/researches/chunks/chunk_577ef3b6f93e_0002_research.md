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
