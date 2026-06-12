# Chunk Research: chunk_cfbb6c0d3775_0001

Source path: `sources/gcc/gcc/config/loongarch/loongarch.cc`  
Line range: 1-9367

## Scope

This chunk covers the beginning and majority of the GCC LoongArch target backend implementation. It includes target-local data structures, ABI argument and return classification, stack frame/prologue/epilogue expansion, constant and symbol classification, address legitimacy, TLS address lowering, move splitting and output templates, cost modeling, vectorization cost hooks, comparison expansion, varargs and block moves, subword atomics, assembly operand printing, section selection, register class/reload hooks, scheduler hooks, thunk/trampoline generation, option state switching, shrink-wrapping helpers, and the beginning of LSX/LASX vector permutation expansion.

The chunk ends inside `loongarch_expand_vec_perm_1`, so the variable vector permutation implementation is incomplete here and must be reconciled with the following chunk.

## APIs And Entry Points

The file starts by defining LoongArch-specific address and constant-loading helpers:

- `loongarch_address_type` and `loongarch_address_info` classify RTL addresses as base+offset, base+index, `LO_SUM`, constant integer, or symbolic.
- `loongarch_load_imm_method` and `loongarch_integer_op` describe the sequence used to synthesize integer constants.
- Global/cached state includes `loongarch_dwarf_regno`, `loongarch_hard_regno_mode_ok_p`, `loongarch_print_operand_punct`, `cached_can_issue_more`, `loongarch_regno_to_class`, `loongarch_tls_symbol`, and `loongarch_previous_fndecl`.

ABI-facing target hook implementations in this chunk include:

- `loongarch_function_arg_boundary`, `loongarch_function_arg`, `loongarch_function_arg_advance`, `loongarch_arg_partial_bytes`, `loongarch_pass_by_reference`, `loongarch_return_in_memory`, `loongarch_function_value`, and `loongarch_libcall_value`.
- `loongarch_setup_incoming_varargs` and `loongarch_va_start`.
- `loongarch_function_ok_for_sibcall`, `loongarch_promote_function_mode` is only referenced later outside this chunk by hook setup and is not defined here.

Frame and call-related APIs visible here include:

- `loongarch_compute_frame_info`, `loongarch_initial_elimination_offset`, `loongarch_expand_prologue`, `loongarch_expand_epilogue`, `loongarch_can_use_return_insn`, `loongarch_return_addr`, `loongarch_set_return_address`, and shrink-wrapping component hooks.
- `loongarch_output_probe_stack_range`, `loongarch_output_mi_thunk`, and `loongarch_trampoline_init`.
- `loongarch_16b_atomic_lock_free_p`, which gates 16-byte lock-free atomics on ifunc support, 64-bit mode, LSX, and SCQ.

RTL/address/move APIs include:

- `loongarch_legitimate_constant_p`, `loongarch_cannot_force_const_mem`, `loongarch_legitimate_address_p`, `loongarch_regno_mode_ok_for_base_p`, `loongarch_split_symbol`, `loongarch_legitimize_address`, `loongarch_legitimize_call_address`, `loongarch_legitimize_move`, `loongarch_move_integer`, `loongarch_emit_move`, and `loongarch_rewrite_mem_for_simple_ldst`.
- Instruction-count helpers such as `loongarch_const_insns`, `loongarch_split_const_insns`, `loongarch_address_insns`, `loongarch_load_store_insns`, `loongarch_idiv_insns`, and immediate predicate helpers.
- Move and asm-output helpers such as `loongarch_split_move_p`, `loongarch_split_move`, `loongarch_split_vector_move`, `loongarch_output_move`, indexed load/store output helpers, branch output helpers, and division output helpers.

Vector and cost APIs include:

- Vector constant recognizers including `loongarch_const_vector_same_val_p`, `loongarch_const_vector_same_bytes_p`, `loongarch_const_vector_same_int_p`, `loongarch_const_vector_shuffle_set_p`, `loongarch_check_vect_par_cnst_half`, and `loongarch_const_vector_vldi`.
- `loongarch_rtx_costs`, `loongarch_address_cost`, `loongarch_insn_cost`, `loongarch_builtin_vectorization_cost`, `loongarch_split_reduction`, and the `loongarch_vector_costs` subclass.
- SIMD mode hooks `loongarch_vector_mode_supported_p`, `loongarch_scalar_mode_supported_p`, `loongarch_preferred_simd_mode`, and `loongarch_autovectorize_vector_modes`.
- Vector permutation helpers `loongarch_expand_vselect`, `loongarch_expand_vselect_vconcat`, `loongarch_try_expand_lsx_vshuf_const`, `loongarch_is_imm_set_shuffle`, `loongarch_expand_lsx_shuffle`, `loongarch_expand_vec_perm_interleave`, `loongarch_expand_vec_perm_even_odd`, `loongarch_expand_vec_interleave`, `loongarch_expand_vec_widen_hilo`, and the first part of `loongarch_expand_vec_perm_1`.

Assembly and platform integration APIs include:

- `loongarch_print_operand`, `loongarch_print_operand_address`, `loongarch_output_ascii`, `loongarch_output_external`, `loongarch_output_dwarf_dtprel`, `loongarch_select_rtx_section`, `loongarch_function_rodata_section`, and `loongarch_in_small_data_p`.
- Register allocation/reload hooks `loongarch_hard_regno_mode_ok`, `loongarch_hard_regno_nregs`, `loongarch_class_max_nregs`, `loongarch_can_change_mode_class`, `loongarch_modes_tieable_p`, `loongarch_preferred_reload_class`, `loongarch_register_move_cost`, `loongarch_memory_move_cost`, `loongarch_secondary_reload`, and `loongarch_ira_change_pseudo_allocno_class`.
- Option and per-function state hooks `loongarch_option_override_internal`, `loongarch_option_override`, `loongarch_option_save`, `loongarch_option_restore`, `loongarch_set_current_function`, `loongarch_reset_previous_fndecl`, and `loongarch_save_restore_target_globals`.
- The `"model"` GNU attribute handler and anchor decision helper `loongarch_use_anchors_for_symbol_p`.

## Control Flow

The ABI argument path centers on `loongarch_get_arg_info`. It first tries named-argument FPR cases: flattened one/two-field floating aggregates, scalar/complex floating modes, and mixed one-FPR/one-GPR aggregates. If no special FPR case applies, it computes word count, varargs alignment, register allocation, and stack spill state. The public argument, return value, pass-by-reference, and partial-argument hooks all reuse this routine, making it the local source of truth for LoongArch calling convention decisions in this chunk.

Aggregate flattening is recursive. `loongarch_flatten_aggregate_field` walks records, arrays, complex values, scalar float fields, and integral fields, rejecting incomplete, variable-sized, or too-large cases and limiting candidates to two flattened fields. This feeds the FPR aggregate and mixed FPR/GPR ABI rules.

Frame generation is split into calculation and emission. `loongarch_compute_frame_info` builds GPR/FPR save masks, offsets for locals, outgoing args, save areas, varargs, pretend args, frame pointer, hard frame pointer, and total size. `loongarch_expand_prologue` uses that frame state to allocate stack in one or two steps, save registers, set up a hard frame pointer, and emit stack clash/static stack checks. `loongarch_expand_epilogue` reverses the process, handles alloca-based stack pointer restoration, emits CFA notes, skips restoring EH data registers on normal returns from EH-return functions, applies EH stack adjustment, and emits return unless doing a sibcall epilogue.

Stack clash probing has two paths. `loongarch_emit_probe_stack_range` emits inline unrolled probes for small bounded ranges or a loop pattern for large ranges, while `loongarch_output_probe_stack_range` prints the loop body assembly used by the pattern. Both rely on guard/probe interval macros and temporary prologue registers.

Constant synthesis flows from `loongarch_build_integer`, which decomposes integer values into up to four operations using low 32-bit load forms plus optional `LU32I`, `LU52I`, or mirror insertion for 64-bit values. `loongarch_integer_cost`, `loongarch_move_integer`, `loongarch_const_insns`, and `loongarch_output_move` consume this representation for costing, RTL expansion, and final instruction selection.

Symbol handling flows through classification, splitting, and printing. `loongarch_classify_symbol` chooses PC-relative, PCREL64, GOT, or TLS symbol kinds based on TLS model, binding, code model, direct extern access, and the `"model"` attribute. `loongarch_symbolic_constant_p`, `loongarch_explicit_relocs_p`, `loongarch_symbol_insns`, and `loongarch_split_symbol` decide whether a symbolic constant can be immediate, must be explicit high/low relocation RTL, or must be loaded via GOT/TLS sequences. `loongarch_print_operand_reloc` later maps those symbol types to assembler relocation names.

Address legitimacy is centralized in `loongarch_classify_address`. It recognizes register, register+offset, register+register indexed, `LO_SUM`, and small constant addresses, then enforces base-register, offset, vector-mode, and symbol relocation constraints. `loongarch_legitimate_address_p`, address-costing, indexed-output helpers, and memory instruction-count logic all call back into this classifier.

TLS lowering is model-specific. `loongarch_legitimize_tls_address` handles local-dynamic/global-dynamic via `__tls_get_addr` or TLS descriptors, initial-exec via GOT load plus thread pointer, and local-exec via `%le_*` relocation sequences plus thread pointer. Extreme code model and explicit relocation settings alter both the sequence and whether two-part PC-relative forms are used.

Move expansion first tries to avoid illegal memory-to-memory or unsupported constant moves. `loongarch_legitimize_move` forces one side to a register when needed, synthesizes constants inline, handles TLS symbols, handles extreme symbolic constants, and falls back to constant pool loads where allowed. `loongarch_split_move` handles multiword scalar/FPR moves and delegates vector splits to `loongarch_split_vector_move`. Final templates in `loongarch_output_move` select GPR, FPR, LSX, LASX, indexed, ptr-offset, constant, and symbolic pseudo-instruction forms.

Comparison expansion normalizes integer operands to word mode and converts awkward constants when profitable. `loongarch_emit_int_compare`, `loongarch_emit_int_order_test`, `loongarch_expand_scc`, `loongarch_expand_conditional_branch`, and `loongarch_expand_conditional_move` emit comparison RTL, conditional branches, setcc, and conditional moves. Floating comparisons use FCC registers and branch/move against zero. Conditional move contains a local optimization that recognizes a preceding true/false value pattern equivalent to conditionally adding/shifting a power-of-two delta.

Cost modeling is broad and architecture-sensitive. `loongarch_rtx_costs` special-cases constants, memory, bitwise idioms, multiply-high patterns, shifts, comparisons, arithmetic, sign/zero extension, integer and floating division, reciprocal/sqrt forms, and register moves. The `loongarch_vector_costs` subclass accumulates loop vector statement/load/store/reduction counts and suggests an unroll factor based on issue capacity unless average or reciprocal approximations are present.

Block moves choose between straight-line and loop expansion. `loongarch_expand_block_move` requires constant length, respects `la_max_inline_memcpy_size`, derives a move alignment, emits straight-line copies for small blocks, and emits a loop when optimizing. The straight-line path loads all chunks before stores to keep pipelines full and avoid overlap assumptions.

QI/HI atomics are implemented by widening to containing SImode memory. `loongarch_expand_atomic_qihi` aligns the address, computes bit shifts and masks, widens old/new values into position, calls a supplied SImode generator, then extracts and narrows the result if one is requested.

Scheduling hooks are lightweight. `loongarch_variable_issue` decrements issue capacity for useful non-ghost instructions, asserts post-reload `TYPE_MULTI` instructions are gone, and caches the value consumed by `loongarch_sched_reorder2`. Issue rate and lookahead are table-driven by `la_target.cpu_tune`.

The chunk-ending vector permutation code builds a shared descriptor `expand_vec_perm_d`, supports direct `vec_select`, LSX `vshuf`, immediate-set shuffle patterns, even/odd extraction, LASX interleave simplification, widening high/low multiply repair, and the beginning of variable LASX permutation expansion. `loongarch_expand_vec_perm_1` starts by clamping selector values, converts 64-bit-element masks to word-element masks, and handles part of the V8SI/V8SF and V16HI/V32QI cases before the chunk ends.

## State And Data Dependencies

Most code is driven by GCC global function and target state:

- `cfun`, `crtl`, `current_function_decl`, `reload_completed`, `frame_pointer_needed`, `can_create_pseudo_p`, `global_options`, `global_options_set`, and `target_option_*` nodes.
- `cfun->machine->frame`, `cfun->machine->varargs_size`, and `cfun->machine->reg_is_wrapped_separately` are central mutable per-function state.
- `la_target`, `loongarch_cost`, `la_opt_explicit_relocs`, `la_max_inline_memcpy_size`, `la_vect_issue_info`, `la_vect_unroll_limit`, ABI settings, code model settings, TLS dialect settings, and ISA feature macros/predicates govern nearly every decision.

The file relies heavily on machine description generated functions and predicates, including `gen_add3_insn`, `gen_stack_tie`, `gen_probe_stack_range`, `gen_load_tls`, `gen_la_pcrel64_two_parts`, `gen_ld_from_got`, `gen_movdi_symbolic_off64`, `gen_call_value_internal`, LSX/LASX vector instruction generators, branch patterns, atomic generator function pointers, and many operand predicates such as `move_operand`, `const_arith_operand`, `splittable_const_int_operand`, `and_operand`, and LSX/LASX mode predicates.

Register state depends on target macros and arrays from LoongArch headers and GCC core: `GP_REG_*`, `FP_REG_*`, `FCC_REG_*`, `RETURN_ADDR_REGNUM`, `THREAD_POINTER_REGNUM`, `STATIC_CHAIN_REGNUM`, `reg_names`, `global_regs`, `call_used_regs`, `fixed_regs`, `reg_class_contents`, `accessible_reg_set`, `reg_renumber`, and ABI clobber data.

Object-format and assembler behavior affects code generation. Explicit relocations, linker relaxation, assembler TLS LE relaxation, call36 support, code model normal/medium/extreme, GOT use, PLT use, LTO plugin availability, small data `-G` handling, and ifunc support all alter emitted RTL or final assembly.

The `"model"` attribute modifies symbol classification and disables section anchors for affected variables. It only accepts `"normal"` and `"extreme"` on non-thread-local, non-register, non-auto variables and rejects duplicates.

## External Dependencies

This chunk includes many GCC core headers for RTL, tree, GIMPLE, calls, reload, scheduling, vectorizer, options, target hooks, diagnostics, sections, and function ABI handling. It depends on LoongArch target headers for register numbers, ABI constants, code models, TLS models, relocation enums, instruction predicates, generated `gen_*` declarations, cost tables, and option resolution functions.

Important external functions/macros not defined in this chunk include:

- LoongArch option/configuration helpers: `loongarch_init_misc_options`, `loongarch_init_target`, `loongarch_config_target`, `loongarch_target_option_override`, and `loongarch_update_gcc_opt_status`.
- Builtin and fenv hook implementations referenced later by target hook registration but outside this line range, such as `loongarch_init_builtins`, `loongarch_builtin_decl`, `loongarch_expand_builtin`, and `loongarch_atomic_assign_expand_fenv`.
- Later vector, conditional, versioning, BitInt, floating type suffix, canary, and final target hook registration code outside this chunk.
- GCC infrastructure routines for constant folding, RTL emission, CFI notes, varargs, vectorizer costing, register allocation, section selection, final assembly, branch shortening, and target globals.

## Risks And Edge Cases

ABI correctness is sensitive to aggregate flattening. The recursive aggregate handling rejects several ambiguous cases, but any mismatch with the LoongArch psABI for packed structs, arrays, complex fields, empty fields, or mixed float/integer aggregates would affect call and return compatibility.

Frame layout has many interacting offsets. Prologue, epilogue, debugger offsets, return-address replacement, shrink wrapping, varargs save area, EH return, alloca, stack clash probing, and save/restore libcalls all consume `cfun->machine->frame`. Incorrect offset calculation or a missed `reg_is_wrapped_separately` bit can corrupt callee saves or produce wrong CFA/debug information.

TLS and symbol lowering are high-risk because behavior changes with code model, explicit relocation policy, assembler support, TLS descriptors, linker relaxation, direct extern access, LTO symbol resolution, and symbol attributes. The code contains explicit comments about disabled nonzero offsets for some relocations and incomplete extreme-code-model offset handling.

Address classification must stay consistent with final output templates. For example, LSX/LASX modes intentionally reject some symbolic/immediate forms, 64-bit indexed addressing is unavailable on LA32, multiword scalar accesses check that every word remains addressable, and `LO_SUM` correctness is partly trusted to the creator.

Move splitting is alias/order-sensitive. Scalar multiword moves protect against low-half overlap, vector GPR-to-GPR moves choose copy direction by register number, and vector FPR/GPR transfers use element insert/extract sequences. Mistakes here can clobber source halves before reading them.

Cost model changes can affect optimization quality rather than functional correctness. Several patterns encode machine-specific assumptions: bstrins/bstrpick profitability, multiply-add vector costing, average/reciprocal unroll suppression, branch lengths, division-by-zero trap cost, and LA464 FCC move behavior.

`loongarch_expand_conditional_move` searches the current RTL sequence for producer insns. That optimization depends on sequence shape and operand identity; stale assumptions could produce missed optimizations or incorrect rewrites if earlier expansion patterns change.

Atomic QI/HI expansion relies on aligned containing SImode operations and correct shift/mask derivation. Alias set and volatility handling are explicitly adjusted, but memory-model correctness depends on the supplied generator and printed fence/barrier semantics.

Operand printing is dense and failure-prone. Many `%` codes assume specific operand classes and relocation types; wrong pairing between md templates and printer cases can cause assembler errors or silent wrong relocations.

The chunk ends mid-function in vector permutation expansion. Any local assessment of `loongarch_expand_vec_perm_1` is incomplete until the next chunk is reviewed.

## Unresolved Cross-Chunk References

The function `loongarch_expand_vec_perm_1` continues after line 9367. The rest of its LASX variable permutation handling, blend logic, default cases, and final target update behavior must be read in the next chunk.

Target hook macro registration starts after this chunk, so this report identifies hook-like functions but cannot confirm every hook binding from within the requested range.

Several later functions listed by symbol search are outside this chunk and must be reconciled later: constant permutation matching after line 9367, vector extract/reduction/unpack/init/condition expansion, software reciprocal/division helpers, vector misalignment support, floating C mode/suffix hooks, BitInt hook, register-pressure classes, function multiversioning, target clone dispatch generation, canary loading, and final `targetm` initialization.

Builtin hooks referenced by future `TARGET_INIT_BUILTINS`, `TARGET_BUILTIN_DECL`, and `TARGET_EXPAND_BUILTIN` registrations are not visible in this chunk.

The generated instruction patterns and predicates used throughout are external to this source file, mostly from LoongArch `.md` files and generated GCC headers. Their constraints must be checked when validating address legitimacy, move splitting, and assembly templates.

The exact definitions of `struct machine_function`, `struct loongarch_frame_info`, `CUMULATIVE_ARGS`, register constants, ABI constants, ISA predicates, code model enums, and cost tables are external to this chunk.
