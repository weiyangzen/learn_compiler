# Research: sources/gcc/gcc/config/alpha/alpha.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2a0ff77fbcbe_0001: lines 1-9323
- chunk_4f8ad10b156d_0002: lines 9324-10840

## Synthesized Findings

### chunk_2a0ff77fbcbe_0001 lines 1-9323

# Chunk Research: chunk_2a0ff77fbcbe_0001

Source path: `sources/gcc/gcc/config/alpha/alpha.cc`  
Line range: 1-9323

## Scope

This chunk covers almost all of the Alpha GCC backend implementation before the later trap-shadow and instruction-alignment pass bodies. It starts with target globals, pass wrappers, option parsing, mode/address/cost hooks, constant and move expansion, unaligned access handling, block move/clear expansion, atomics, scheduling hooks, machine-function state, VMS condition-handler support, operand printing, ABI argument/return/varargs handling, target builtins and folding, frame layout, prologue/epilogue generation, function assembly output, OSF thunks, filename directives, and the start of the trap-shadow dependency summarizer.

The chunk ends mid-function in `summarize_insn` at line 9323. The actual `alpha_handle_trap_shadows` implementation and the EV4/EV5 instruction alignment code are declared and wrapped here, but their main bodies continue outside this chunk.

## Target State and Pass Entry Points

Global target state initialized in this chunk includes:

- CPU/tuning state: `alpha_tune`, `alpha_cpu`, `alpha_cpu_name`.
- Floating-point behavior: `alpha_tp`, `alpha_fprm`, `alpha_fptm`.
- Function/output state: `inside_function`, `alpha_function_needs_gp`, `alpha_fnname`, `num_source_filenames`, `current_function_file`, `alpha_arg_offset`, `alpha_auto_offset`.
- Memory and relocation state: `alpha_memory_latency`, `alpha_next_sequence_number`, `alpha_this_literal_sequence_number`, `alpha_this_gpdisp_sequence_number`, `tls_get_addr_libfunc`.
- Per-function state in `machine_function`: save-area mask/size, frame size, cached GP save slot, VMS condition-handler use, and VMS linkage map.

Two RTL pass wrappers are defined:

- `make_pass_handle_trap_shadows` executes `alpha_handle_trap_shadows` when trap precision is not program precision or exceptions are enabled.
- `make_pass_align_insns` executes `alpha_align_insns` for optimized EV4/EV5 code when post-reload scheduling is active, trap precision is not instruction precision, and size optimization is off.

Both pass bodies are unresolved cross-chunk references: only the wrappers and gates are in this chunk.

## Option and Mode Hooks

`alpha_option_override` parses Alpha target options and sets backend defaults:

- Maps `-mcpu` and `-mtune` names such as `ev4`, `ev5`, `ev56`, `pca56`, `ev6`, and `ev67` to processor kind, ISA feature masks, and cache defaults.
- Sets IEEE/trap defaults, then applies `-mtrap-precision`, `-mfp-rounding-mode`, and `-mfp-trap-mode`.
- Forces Go toward IEEE mode unless explicitly overridden.
- Forces EV6 trap precision to program precision because EV6 has precise arithmetic traps.
- Rejects or downgrades unsupported VAX float combinations, including 128-bit `long double`.
- Parses `-mmemory-latency` as an integer, cache-level shorthand (`L1`/`L2`/`L3`), or `main`, feeding `alpha_memory_latency`.
- Sets the default small-data threshold to 8 bytes and infers `TARGET_SMALL_DATA` from PIC level.
- Installs `alpha_init_machine_status` and adjusts real-mode formats for VAX floating point.

`alpha_override_options_after_change` supplies default 16-byte function/loop/jump alignment strings when the corresponding alignment flags are enabled.

Mode support hooks:

- `alpha_scalar_mode_supported_p` accepts integer modes through `TImode`, `SFmode`, `DFmode`, and `TFmode` only when X-floating library support exists.
- `alpha_vector_mode_supported_p` exposes `V8QImode`, `V4HImode`, and `V2SImode`, even without `TARGET_MAX`, so generic vector expansion can still operate on moves or lowered operations.
- Optional `alpha_mangle_type` maps 128-bit `long double` to the alternate C++ mangling code when configured.

## Addressing, TLS, and Symbol Legitimacy

Address hooks and helpers implement Alpha's register-plus-displacement model with special cases for explicit relocations and unaligned addressing:

- `alpha_legitimate_address_p` accepts base registers, constant addresses, base-plus-constant, DImode `AND -8` unaligned addresses, OpenVMS linkage symbols, small-data symbols, and `LO_SUM` forms over a valid base for local/TLS 32-bit relocations.
- `alpha_legitimize_address_1` splits large register displacements into high/low addends, folds constant symbolic addends through pseudos when possible, expands explicit-reloc local symbols as `HIGH`/`LO_SUM`, and emits TLS sequences for global-dynamic, local-dynamic, initial-exec, and local-exec models.
- `get_tls_get_addr`, `tls_symbolic_operand_type`, and `tls_symbolic_operand_1` classify and build TLS relocation/libcall state.
- `decl_has_samegp`, `alpha_in_small_data_p`, `some_small_symbolic_operand_int`, and `split_small_symbolic_operand` determine GP sharing and small-data treatment.
- `alpha_cannot_force_const_mem` prevents symbolic operands from being spilled to constant pools, which is important for TLS and explicit relocations.
- `alpha_function_ok_for_sibcall` only permits direct sibling calls to declarations that share the same GP.
- `alpha_cannot_copy_insn_p` blocks copying of explicit-relocation/gpdisp and JSR-like insns after reload when the machine description marks them as not copyable.
- `alpha_legitimize_reload_address` gives reload a specialized split for large hard-register displacements, preserving low displacement in the memory operand and pushing a reload for the high part.

Risks here center on relocation pairing and aliasing. GP-displacement sequence numbers must remain one-to-one across printed insns, TLS libcall blocks must preserve call-used argument registers and equivalence notes, and `LO_SUM` forms are deliberately avoided for modes wider than a word to prevent offset wraparound.

## Costs, Reload Classes, and Memory Flags

The chunk defines per-processor and size-focused `alpha_rtx_cost_data`, then uses it through:

- `alpha_register_move_cost`: general/FP moves are cheap within a class; integer/FP transfers are more expensive, especially without `TARGET_FIX`.
- `alpha_memory_move_cost`: scales memory movement cost by `alpha_memory_latency`.
- `alpha_rtx_costs`: costs integer/floating arithmetic, constants, TLS/symbol references, shifts, conditional moves, divides, memory, conversions, and simple address constants.
- `alpha_adjust_cost`, `alpha_issue_rate`, and `alpha_multipass_dfa_lookahead`: scheduler hooks using memory latency and EV4/EV5/EV6 issue widths/lookahead.

Reload and memory helpers:

- `resolve_reload_operand` maps pseudo reload operands to their equivalent memory.
- `alpha_preferred_reload_class` avoids pushing problematic constants into FP reloads and routes other constants toward general registers.
- `alpha_secondary_reload` supplies reload patterns for non-BWX subword memory and scratch general registers for FP/integer awkward cases.
- `alpha_secondary_memory_needed` and `alpha_secondary_memory_needed_mode` require memory temporaries between FP and non-FP classes without FIX, widening small integer modes to word size.
- `alpha_set_memflags` propagates volatile/notrap/readonly flags into generated memory references but intentionally does not propagate alias sets through unaligned-address transformations.

## Constant, Move, Compare, and Conditional Expansion

Constant materialization is handled by:

- `zap_mask`, `alpha_expand_zap_mask`, and `alpha_extract_integer` for byte-mask and integer extraction logic.
- `alpha_emit_set_const_1`, `alpha_emit_set_const`, and `alpha_emit_set_long_const`, which search for short sequences using signed 16-bit chunks, complements, shifts, and zapnot-style masks, then fall back to deterministic 64-bit decomposition when allowed.
- `alpha_legitimate_constant_p` and `alpha_split_const_mov`, which cap normal constant moves at roughly three insns unless `TARGET_BUILD_CONSTANTS` permits longer construction.

Move expansion:

- `alpha_expand_mov` handles memory-output forcing, symbolic address legalization, large integer splitting, and constant-pool fallback.
- `alpha_expand_mov_nobwx` expands QI/HI loads and stores on non-BWX targets using aligned word loads/stores or unaligned load/store sequences.
- `alpha_expand_mov_safe_bwa` emits LL/SC loops for safe subword stores when byte/word stores are not safe enough.
- `alpha_expand_movmisalign` routes explicit misaligned moves through unaligned load/store helpers.
- `alpha_split_tmode_pair` splits `TImode`/`TFmode` moves into two `DImode` halves, with optional overlap repair.
- `alpha_split_tfmode_frobsign` implements TF sign-bit frobbing for neg/abs split patterns.

Comparison and selection:

- `alpha_emit_floatuns` emits unsigned DImode-to-float conversion with a negative-input slow path.
- `alpha_emit_conditional_branch`, `alpha_emit_setcc`, and `alpha_emit_conditional_move` rewrite unsupported Alpha comparisons by reversing/swapping predicates, forcing operands into valid registers/immediates, and handling `TFmode` via X-floating comparison libcalls.
- `alpha_split_conditional_move` rewrites some constant-result conditional moves into setcc plus arithmetic/shift/negation sequences.

Important risks include late RTL phases where pseudos cannot be created, special DFmode IEEE combine-prevention via `CCmode`, and avoiding pointer/symbol compare rewrites that would incorrectly fold address comparisons against constants.

## X-Floating Library Calls

`TFmode`/X-floating support is implemented through runtime calls rather than normal insns:

- `xfloating_ops` and `vax_cvt_ops` map arithmetic, comparisons, and conversions to OSF or VMS libcall names.
- `alpha_lookup_xfloating_lib_func` lazily initializes libfunc RTX values.
- `alpha_compute_xfloating_mode_arg` translates Alpha rounding/trap state to the libcall mode argument.
- `alpha_emit_xfloating_libcall` implements the special calling convention: TF arguments use integer register pairs beginning at `$16`, DF arguments use FP registers beginning at `$f16`, DImode/int arguments use integer argument registers, and TF results come back in `$16/$17`.
- `alpha_emit_xfloating_arith`, `alpha_emit_xfloating_compare`, and `alpha_emit_xfloating_cvt` build the arithmetic, comparison, and conversion wrappers.

Cross-chunk dependencies are the machine description patterns and predicates that call these helpers. Correctness depends on matching the nonstandard X-floating libcall ABI and on the equivalence notes passed to `emit_libcall_block`.

## Unaligned Access, Block Move, and Block Clear

Unaligned memory support is extensive:

- `get_aligned_mem`, `get_unaligned_address`, and `get_unaligned_offset` compute widened aligned references and byte/bit offsets while accounting for reload replacements.
- `alpha_expand_unaligned_load` uses `ldq_u`-style aligned quad loads plus `ext*` instructions, with a BWX shortcut for 2-byte loads.
- `alpha_expand_unaligned_store` uses load/mask/insert/store sequences, stores the high part before the low part for degenerate aligned overlap, and has a BWX 2-byte shortcut.
- `alpha_expand_unaligned_store_safe_partial` emits safe byte/word stores on BWX targets and LL/SC loops on non-BWX targets, including hand-built masks for 3/5/6/7-byte cases.
- `alpha_expand_unaligned_load_words`, `alpha_expand_unaligned_store_words`, and `alpha_expand_unaligned_store_words_safe_partial` handle bulk consecutive unaligned quadwords for block operations.
- `alpha_get_mem_rtx_alignment_and_offset` combines `MEM_ALIGN`, register pointer alignment, and tree `MEM_REF`/`COMPONENT_REF` offsets to discover stronger alignment.

`alpha_expand_block_move` handles constant-size moves up to `MAX_MOVE_WORDS * UNITS_PER_WORD` (64 bytes). It loads all source pieces before storing, chooses DImode/SImode/HImode/QImode chunks according to source alignment and BWX/safe-partial settings, coalesces small pieces in safe-partial mode, and then emits aligned or unaligned stores.

`alpha_expand_block_clear` similarly clears constant-size blocks up to 64 bytes. It handles unaligned prefixes, aligned quad/long/half/byte stores, a special large aligned longword-plus-`stq_u` sequence, and safe partial non-BWX clear loops through `alpha_expand_clear_safe_partial_nobwx`.

The main risk is memory aliasing around `AND -8` addresses. The code repeatedly clears alias sets for transformed unaligned MEMs because they may alias neighboring objects. Safe-partial paths must also preserve async-signal and multithread safety through LL/SC retry loops.

## Atomics

Atomic expansion is based on load-locked/store-conditional loops:

- `alpha_pre_atomic_barrier` and `alpha_post_atomic_barrier` emit memory barriers around operations according to GCC memory models.
- `alpha_emit_unlikely_jump` emits retry/failure branches with very-unlikely profile notes.
- `emit_insxl` inserts QI/HI/SI/DI values into the proper byte position for subword atomics.
- `alpha_split_atomic_op` handles fetch-op patterns for binary operations and a special `NOT` form.
- `alpha_split_compare_and_swap` handles normal-width CAS, including weak/non-weak loop behavior and failure-order label placement.
- `alpha_expand_compare_and_swap_12` and `alpha_split_compare_and_swap_12` implement QI/HI CAS by widening to an aligned DImode word, extracting/masking the target byte/halfword, and preserving relevant memory volatility/barrier aliasing.
- `alpha_split_atomic_exchange`, `alpha_expand_atomic_exchange_12`, and `alpha_split_atomic_exchange_12` implement full-width and subword exchange.

Subword atomics depend on `mem_noofs_operand` forcing the address into a register before expansion. The widened DImode MEM must preserve volatility and memory-barrier alias-set state from the original MEM.

## ABI, Calls, Returns, Varargs, and Trampolines

Calling-convention hooks:

- `alpha_function_arg`, `alpha_function_arg_advance`, and `alpha_arg_partial_bytes` implement the six-register argument window for OSF and OpenVMS, using integer registers from `$16` and FP registers from `$f16` when enabled.
- `alpha_return_in_memory`, `alpha_function_value_1`, `alpha_function_value`, `alpha_libcall_value`, and `alpha_function_value_regno_p` define return-in-register vs return-in-memory behavior. Integer/vector returns use `$0/$1`, FP returns use `$f0/$f1`, complex floats return in a `PARALLEL`.
- `alpha_pass_by_reference` passes TF/TC and some unnamed SF/SC varargs by invisible reference to avoid Alpha FP register canonicalization problems.
- `alpha_split_complex_arg` leaves `TCmode` unsplit.

Varargs:

- `alpha_build_builtin_va_list` returns a pointer for VMS and a record `{ __base, __offset }` for OSF.
- `alpha_stdarg_optimize_hook` recognizes direct GPR/FPR varargs save-area references and records whether integer and/or FP register saves are actually needed.
- `alpha_setup_incoming_varargs` emits argument-register home saves for VMS and selective integer/FP register save blocks for OSF.
- `alpha_va_start`, `alpha_gimplify_va_arg_1`, and `alpha_gimplify_va_arg` initialize and consume the OSF va-list record, including the split FP save area and indirect-by-reference varargs.

Other ABI helpers:

- `alpha_trampoline_init` constructs OSF executable trampolines or VMS bounded procedure descriptors, stores function/static-chain values, flushes the instruction stream, and optionally calls `__enable_execute_stack`.
- `alpha_return_addr` returns the initial RA for count zero.
- `alpha_gp_save_rtx` lazily creates and inserts a stack slot containing the GP for buggy LDGP/EH paths.
- `alpha_instantiate_decls` finalizes that GP save slot.

Risks include ABI compatibility for unpromoted `_Float32`/complex varargs, OpenVMS structure-return exceptions, and the nonstandard VMS condition-handler/procedure-descriptor contract.

## Builtins and Folding

The chunk defines `enum alpha_builtin`, `code_for_builtin`, builtin descriptor tables, and global tree types/declarations for Alpha builtins.

Initialization and expansion:

- `alpha_init_builtins` creates DImode and vector types, registers zero-, one-, and two-argument builtins, gates MAX/CIX builtins on target feature masks, and registers VMS condition-handler builtins for OpenVMS.
- `alpha_expand_builtin` maps builtin calls to generated insn patterns using `code_for_builtin`, expanding arguments to the pattern operand modes/predicates and returning a target register for non-void builtins.
- `alpha_builtin_decl` exposes declarations by backend builtin code.
- `alpha_builtin_function` and `alpha_add_builtins` are local registration helpers.

Folding:

- `alpha_fold_builtin` folds byte manipulation builtins (`cmpbge`, `ext*`, `ins*`, `msk*`, `zap`, `zapnot`), MAX vector min/max builtins, `perr`, pack/unpack builtins, and CIX count builtins when operands are constant or partially constant.
- `alpha_gimple_fold_builtin` rewrites `__builtin_alpha_umulh` into `MULT_HIGHPART_EXPR`.

The folding code depends on the DImode representation of vector-ish Alpha byte/word operations and uses view conversions to model vector min/max. Feature gating is target-flag based, so any future ISA option changes must keep builtin tables and `code_for_builtin` aligned.

## Assembly Output and Operand Printing

Operand printing:

- `get_trap_mode_suffix` and `get_round_mode_suffix` translate insn attributes and current FP mode state into Alpha instruction suffixes.
- `alpha_print_operand_punct_valid_p` permits Alpha punctuation modifiers.
- `alpha_print_operand` implements many machine-description format codes, including current function name (`%~`), local-dynamic TLS name (`%&`), FP suffixes (`%,`, `%-`), relocation sequence numbers (`%#`, `%*`), lituse notes (`%J`, `%j`), zero-register printing (`%r`, `%R`), constant transforms (`%N`, `%P`, `%h`, `%L`, `%m`, `%M`, `%U`, `%s`), comparisons (`%C/%D/%c/%d`), divide names (`%E`), unaligned suffix (`%A`), and default address/constant output.
- `alpha_print_operand_address` prints normal displacement addresses, `LO_SUM` explicit relocations (`gprel/gprellow`, `dtprel/dtprello`, `tprel/tprello`), OpenVMS symbol addresses, and unaligned `AND` addresses.

Function/file output:

- `alpha_start_function` emits `.ent`, optional OSF no-GP label, VMS nested-function trampoline entry, function label, `.base`, IEEE `.eflag`, debug offsets, `.frame`, `.mask`, `.fmask`, VMS `.fp_save`, VMS condition-handler descriptors, and optional VMS crash-debug name data.
- `alpha_output_function_end_prologue` emits `.prologue`.
- `alpha_end_function` emits a trailing nop after terminal calls when needed, writes VMS linkages, emits `.end`, and clears `inside_function`.
- `alpha_output_mi_thunk_osf` generates RTL for OSF C++ thunks, adjusts `this`, handles vcall offsets, emits a sibling call, and then runs final emission directly.
- `alpha_output_filename` maintains numbered `.file` directives and avoids duplicate current filenames.

The assembly side is tightly coupled to Alpha assembler conventions and relocation syntax. Relocation sequence globals are mutable during final printing, and VMS/OSF paths diverge heavily.

## Frame Layout, Prologue, and Epilogue

Frame state:

- `alpha_procedure_type` classifies OpenVMS functions as null, register, or stack procedures.
- `vms_unwind_regno`, `vms_save_fp_regno`, and `vms_base_regno` communicate VMS frame decisions.
- `alpha_compute_frame_layout` computes saved-register masks, save-area size, and final frame size. It accounts for callee-saved live regs, EH return data registers, RA killing, VMS procedure kind, condition-handler slots, outgoing args, pretend args, and OSF 16-byte stack alignment.
- `direct_return`, `alpha_initial_elimination_offset`, `alpha_vms_can_eliminate`, and `alpha_vms_initial_elimination_offset` expose frame-elimination/direct-return behavior to the rest of GCC.
- VMS-specific `common_object_handler`, `vms_attribute_table`, and `vms_output_aligned_decl_common` implement the `common_object` attribute and common-object emission.

Prologue helpers:

- `alpha_find_lo_sum_using_gp` detects GP-based `LO_SUM` references.
- `alpha_does_function_need_gp` scans emitted insns to decide whether OSF GP setup is required.
- `alpha_store_data_bypass_p` and helper customize DFA bypass checks for store-data dependencies while ignoring `TRAP_IF`.
- `set_frame_related_p`, `FRP`, `emit_frame_store_1`, and `emit_frame_store` attach unwind/CFA notes to generated prologue saves.

`alpha_expand_prologue`:

- Records static stack usage.
- Emits OSF GP setup and optional mcount.
- Probes large stacks for stack-check/stack-clash protection, with a generated probe loop for very large frames.
- Adjusts SP once in the prologue and annotates CFA state.
- Handles large save-area offsets through a temporary save-area base register.
- Saves VMS PV, RA, and all saved registers in stack order with unwind notes.
- Sets up VMS register/stack procedures, base register, hard frame pointer, and outgoing-args allocation.
- Sets OSF frame pointer when needed and emits a prologue blockage when faulting instructions must not be scheduled into the prologue.

`alpha_expand_epilogue`:

- Restores SP from FP when needed.
- Handles large save-area offsets with a temporary register.
- Restores saved registers, deferring true frame-pointer restoration until just before SP restoration.
- Handles EH return stack adjustment.
- Materializes large frame-size additions late, using constant-building helpers when needed.
- Emits blockages around ordered FP/SP restoration and attaches CFA restore/def-cfa notes.
- Restores VMS register-procedure FP even when no frame-size adjustment is needed.

Risks are concentrated in unwind correctness: save/restore order, CFA notes, VMS procedure descriptors, one-time SP adjustment in the prologue, stack-probe equivalence notes, and late constant materialization when constant pools are no longer available.

## VMS Condition Handlers and Linkage

This chunk includes the condition-handler builtin expansions:

- `alpha_expand_builtin_establish_vms_condition_handler` saves the old handler from `fp+8`, stores the new handler, and marks the current function as using a handler.
- `alpha_expand_builtin_revert_vms_condition_handler` installs a null handler through the same path.

The actual VMS linkage-entry structures are forward-declared through `struct alpha_links` and stored in `machine_function::links`, but linkage writing and `alpha_use_linkage` implementation continue after this chunk. `alpha_start_function` and `alpha_end_function` already depend on those later routines for final VMS procedure/linkage output.

## Trap-Shadow Summarizer Start

The last section begins trap-shadow analysis:

- `shadow_summary` tracks used and defined integer registers, FP registers, and memory.
- `summarize_insn` recursively walks RTL and records register/memory uses and defs for `SET`, `CLOBBER`, `USE`, `ASM_OPERANDS`, `PARALLEL`, `SUBREG`, `REG`, `MEM`, constants, common unary/binary operations, and then falls back to `GET_RTX_FORMAT`.

The chunk ends inside the fallback `case 'E'` handling. The completion of `summarize_insn`, the trap-shadow insertion algorithm, and instruction-alignment machinery are unresolved cross-chunk references.

## Dependencies

Primary GCC dependencies visible in this chunk:

- Core RTL/tree/GIMPLE APIs from included headers: `rtl.h`, `tree.h`, `emit-rtl.h`, `expr.h`, `recog.h`, `reload.h`, `calls.h`, `varasm.h`, `output.h`, `gimple*`, `tree-stdarg.h`, `df.h`, and scheduler/final APIs.
- Alpha machine-description generated interfaces: `gen_*` pattern builders, `CODE_FOR_*`, `get_attr_*`, register classes, predicates, constraints, unspec codes, and target macros from `alpha.h`, `alpha.md`, `predicates.md`, `constraints.md`, and generated headers.
- Target option macros and strings from `alpha.opt` and subtarget headers: `TARGET_BWX`, `TARGET_MAX`, `TARGET_FIX`, `TARGET_CIX`, `TARGET_EXPLICIT_RELOCS`, `TARGET_SMALL_DATA`, `TARGET_FLOAT_VAX`, `TARGET_ABI_OSF`, `TARGET_ABI_OPEN_VMS`, `TARGET_SAFE_PARTIAL`, `TARGET_SAFE_BWA`, and many others.
- ABI and OS hooks: VMS helpers such as `vms_start_function`, `vms_patch_builtins`, `vms_output_aligned_decl_common`, and later linkage functions; OSF-specific thunk and GP behavior.
- Runtime/libgcc dependencies: `__tls_get_addr`, X-floating OTS routines, VMS `__gcc_shell_handler`, optional `__enable_execute_stack`, profiling `mcount` support.

## Open Cross-Chunk References

- `alpha_handle_trap_shadows` is declared and pass-wrapped here, but its body begins after this chunk.
- `alpha_align_insns` and related EV4/EV5 grouping/nop helpers are declared and pass-wrapped here, but their implementation is later.
- `summarize_insn` is incomplete at line 9323.
- `alpha_links`, `alpha_use_linkage`, `alpha_write_linkage`, and VMS linkage output are only partially represented here; the full implementation continues later.
- Target hook table initialization (`targetm = TARGET_INITIALIZER`) is outside this chunk, so this report infers hook usage from function names and local `#define TARGET_COMPUTE_FRAME_LAYOUT`.
- Machine-description pattern definitions and predicates are external to this file; correctness of most expand/split helpers depends on those external RTL patterns.


### chunk_4f8ad10b156d_0002 lines 9324-10840

# Chunk Research: chunk_4f8ad10b156d_0002

Source path: `sources/gcc/gcc/config/alpha/alpha.cc`  
Line range: 9324-10840

## Scope

This chunk covers the tail of RTL trap-shadow expression summarization, the Alpha trap-shadow insertion pass body, EV4/EV5 instruction grouping and alignment padding helpers, Alpha machine-dependent reorg workarounds, assembler/section startup helpers, OpenVMS linkage helpers, final register/mode/fenv target hooks, and the `targetm` hook table initialization.

## APIs and Entry Points

- `alpha_handle_trap_shadows()` is the implementation called by the earlier `trap_shadows` RTL pass. It scans the current function's RTL stream and inserts `trapb` instructions when Alpha trap precision and exception-safety rules require them.
- `alphaev4_insn_pipe()` and `alphaev5_insn_pipe()` classify recognized Alpha instructions into processor-specific issue slots from `get_attr_type()` and `get_attr_length()`.
- `alphaev4_next_group()` and `alphaev5_next_group()` consume RTL instructions into one issue group, returning the next unconsumed instruction plus group slot mask and byte length.
- `alphaev4_next_nop()` and `alphaev5_next_nop()` choose a padding instruction (`nop`, `fnop`, or `unop`) that fills a free issue slot for the active processor model.
- `alpha_align_insns_1()` is the generic alignment-padding loop parameterized by the processor-specific group scanner and NOP chooser. `alpha_align_insns()` dispatches it for EV4 or EV5.
- `alpha_pad_function_end()` inserts an `unop` after sibling or noreturn calls immediately followed by an explicit GP-load sequence.
- `alpha_reorg()` is installed as `TARGET_MACHINE_DEPENDENT_REORG`; it runs the GP-load linker-relaxation workaround and appends an `unop` after a terminal trap instruction.
- `alpha_file_start()` emits Alpha assembler mode directives at file start.
- ELF helpers include `alpha_elf_reloc_rw_mask()`, `alpha_elf_select_rtx_section()`, and `alpha_elf_section_type_flags()`.
- `alpha_arg_type()`, `alpha_arg_info_reg_val()`, `alpha_use_linkage()`, `alpha_write_one_linkage()`, `alpha_write_linkage()`, `vms_asm_named_section()`, `vms_asm_out_constructor()`, and `vms_asm_out_destructor()` are OpenVMS-specific or conditionally stubbed linkage/ABI helpers.
- `alpha_init_libfuncs()`, `alpha_conditional_register_usage()`, `alpha_canonicalize_comparison()`, `alpha_atomic_assign_expand_fenv()`, `alpha_hard_regno_mode_ok()`, `alpha_modes_tieable_p()`, `alpha_can_change_mode_class()`, and `alpha_c_mode_for_floating_type()` implement target hooks or hook callees.
- The final macro block maps many GCC target hooks to Alpha implementations, ending with `struct gcc_target targetm = TARGET_INITIALIZER;` and inclusion of `gt-alpha.h`.

## Control Flow

The first visible line finishes `summarize_insn()`, whose earlier body recursively walks RTL and accumulates integer-register, FP-register, and memory use/definition masks in `shadow_summary`. `alpha_handle_trap_shadows()` initializes an empty shadow and scans `get_insns()` linearly. Exception region begin/end notes update `exception_nesting`; epilogue notes, returns, branches, calls, labels, and unsafe instruction summaries can close a pending trap shadow. Closing normally emits `gen_trapb()` before the current instruction and tags both the inserted trap barrier and current instruction with `TImode`; a bare `BARRIER` closes without inserting `trapb`.

For instruction-precision traps with optimization enabled, the pass delays `trapb` while the current shadow satisfies the documented constraints: no destination register is reused, no live-on-entry operand location is overwritten, and no branch/call/label enters the shadow. New trapping instructions begin or extend a shadow when inside exception regions or when requested precision is function/instruction level.

Instruction alignment flows through processor-specific grouping. Each `*_next_group()` starts at an RTL instruction, ignores notes and `USE`/`CLOBBER`, classifies each instruction into issue slots, stops on full slots, unrecognized/complex instructions, branch boundaries, non-insns, or `TImode` boundaries inserted by the scheduler. Unrecognized asm is represented with `len = -1` so the outer loop knows alignment is no longer precise.

`alpha_align_insns_1()` first calls `shorten_branches(get_insns())`, computes a known alignment bounded by `max_align`, then walks groups. Labels resynchronize known alignment via `label_to_alignment()`. Complex asm loses offset knowledge. If a group is larger than the known alignment, the code emits a `gen_realign()` before the group or its label unless this would split a call from its GP reload under explicit relocations. If a group would cross the current aligned block, the code inserts calculated processor-appropriate NOPs before labels/branches/calls or before the current instruction, then advances `ofs` modulo `align`.

`alpha_reorg()` performs late RTL edits. When the current function has exception handlers, it calls `alpha_pad_function_end()` to prevent linker relaxation from deleting GP-load instructions after sibling/noreturn calls. It then inspects the last active instruction; if it is a `PARALLEL` whose first element is unconditional `TRAP_IF`, it emits `gen_unop()` after it so backtraces keep the post-trap PC inside the function.

The file-start and section helpers are direct emitters. The OpenVMS linkage path lazily creates per-function linkage symbols in `cfun->machine->links`, resolves transparent aliases, records whether the reference needs full linkage or code address only, and later writes the `.link`, `.pdesc`, and per-symbol linkage entries.

## State and Data

- Trap-shadow state is local to `alpha_handle_trap_shadows()`: `trap_pending`, `exception_nesting`, and `shadow_summary shadow`. It depends on global `alpha_tp`, `optimize`, and exception region notes in the RTL stream.
- Alignment state in `alpha_align_insns_1()` includes known `align`, current offset `ofs`, previous and current issue-slot masks, group `len`, and `ldgp`, which is initialized from global `alpha_function_needs_gp`.
- Instruction grouping uses bitmask enums `alphaev4_pipe` and `alphaev5_pipe`. EV4 models integer box slots; EV5 models integer and FP slot combinations.
- OpenVMS linkage state is stored in `cfun->machine->links`, a GC-managed `hash_map<nofree_string_hash, alpha_links *>`; each `alpha_links` holds the original function symbol, generated linkage symbol, and relocation kind.
- Target-wide mutable tables touched here include `fixed_regs[]` and `call_used_regs[]` when `TARGET_FPREGS` is false.
- Hook initialization mutates preprocessor target hook macros only at compile time; runtime initialization is the `targetm` object.

## Dependencies

This chunk depends heavily on GCC RTL APIs and target-generated Alpha interfaces: `rtx`, `rtx_insn`, `PATTERN`, `GET_CODE`, `NEXT_INSN`, `next_nonnote_insn`, `prev_nonnote_insn`, `emit_insn_before`, `emit_insn_after`, `gen_trapb`, `gen_realign`, `gen_nop`, `gen_fnop`, `gen_unop`, `recog_memoized`, and generated instruction attributes such as `get_attr_type`, `get_attr_length`, and `get_attr_trap`.

It also depends on GCC assembler and section infrastructure (`asm_out_file`, `default_file_start`, `assemble_name`, `switch_to_section`, `assemble_integer`, section flags, `default_section_type_flags`), target option globals (`TARGET_ABI_OSF`, `TARGET_ABI_OPEN_VMS`, `TARGET_EXPLICIT_RELOCS`, `TARGET_SMALL_DATA`, `TARGET_FPREGS`, `TARGET_LONG_DOUBLE_128`, `alpha_tune`, `alpha_cpu`), and tree-building helpers used by the atomic fenv hook.

The hook table references many functions defined outside this chunk, including address legitimization, scheduling, builtin, calling convention, varargs, trampoline, reload, scalar/vector mode, option override, and print-operand helpers. Their behavior is not visible here but they become part of the same `targetm` integration surface.

## Risks and Edge Cases

- Trap-shadow correctness is safety-critical: an omitted or misplaced `trapb` can break Alpha precise exception semantics. The delayed-shadow optimization relies on conservative RTL summarization from the previous chunk; unsupported RTL forms hit `gcc_unreachable()`.
- The optimized trap-shadow path mutates `shadow` before checking whether the current instruction violates live-on-entry rules. This is intentional for the current bitmask test but is subtle and tied to the assertion around trapping self-dependencies.
- `exception_nesting` is incremented/decremented directly from notes; malformed note pairing would disturb trap insertion.
- Alignment relies on Haifa scheduler `TImode` boundaries and generated instruction attributes. Comments explicitly note imperfect branch scheduling and unscheduled final basic-block instructions, especially for EV5.
- Inline asm loses alignment knowledge through `len = -1`; the implementation assumes asm does not misalign subsequent instructions after resetting known alignment to 4.
- Padding avoids splitting a call from an explicit-reloc GP reload, but similar hazards outside the recognized call/GP pattern would need separate handling.
- The `ldgp` byte countdown prevents padding inside the initial GP-load sequence; if that sequence shape changes outside this chunk, the fixed `8` byte assumption can become stale.
- OpenVMS linkage symbol creation uses function-local numbering and alias following. Wrong alias handling or `rkind` overwrites can affect emitted linkage records for mixed full-linkage and code-address references.
- `alpha_atomic_assign_expand_fenv()` silently returns without setting expressions on non-OSF ABIs; callers must tolerate a target hook that declines expansion.
- Final target hook wiring is broad. A mismatched hook signature or ABI-specific macro condition can affect unrelated compiler phases.

## Unresolved Cross-Chunk References

- The beginning of `summarize_insn()` and the definition of `struct shadow_summary` are immediately before this chunk and are required to fully validate trap-shadow dataflow.
- The pass declarations and gates for `alpha_handle_trap_shadows()` and `alpha_align_insns()` are earlier in the file; they determine when these routines run.
- `alpha_function_needs_gp` is set earlier during function prologue analysis and controls alignment padding around initial GP setup here.
- Many hook targets named in the final macro block are defined in earlier chunks, so this chunk shows registration but not implementation.
- Generated Alpha machine description artifacts provide `TYPE_*`, `TRAP_*`, `UNSPECV_LDGP1`, and the `gen_*` emitters used here.
- The OpenVMS ABI support depends on earlier declarations such as `vms_attribute_table`, `alpha_vms_can_eliminate`, `vms_valid_pointer_mode`, `alpha_procedure_type`, and CUMULATIVE_ARGS layout.

