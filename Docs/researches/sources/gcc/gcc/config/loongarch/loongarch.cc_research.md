# Research: sources/gcc/gcc/config/loongarch/loongarch.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cfbb6c0d3775_0001: lines 1-9367
- chunk_612dd350a923_0002: lines 9368-12517

## Synthesized Findings

### chunk_cfbb6c0d3775_0001 lines 1-9367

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


### chunk_612dd350a923_0002 lines 9368-12517

# Chunk Research: chunk_612dd350a923_0002

Source path: `sources/gcc/gcc/config/loongarch/loongarch.cc`  
Line range: 9368-12517

## Scope

This chunk covers the final part of LASX variable vector permutation expansion, constant vector permutation recognition and lowering, vector extract/reduction/unpack/init helpers, vector compare/conditional lowering, floating reciprocal/sqrt approximation helpers, vector misalignment and mode hooks, function multiversioning support, stack canary address materialization, and the final `targetm` hook table for the LoongArch GCC backend.

The chunk begins in the middle of `loongarch_expand_vec_perm_1`, so its initial local variables and earlier mode cases are defined in the previous chunk. It ends at `struct gcc_target targetm = TARGET_INITIALIZER` and includes `gt-loongarch.h`.

## APIs And Entry Points

Vector permutation APIs:

- `loongarch_expand_vec_perm_1` tail handles LASX byte/halfword variable shuffles by permuting 128-bit halves with `gen_lasx_xvpermi_d`, running `gen_simd_vshuf`, then blending two candidate results with `loongarch_expand_vec_cond_expr` when two input operands are involved.
- `loongarch_is_quad_duplicate`, `loongarch_is_extraction_permutation`, `loongarch_is_lasx_lowpart_interleave`, `loongarch_is_lasx_lowpart_interleave_2`, `loongarch_is_lasx_highpart_interleave`, `loongarch_is_lasx_highpart_interleave_2`, and `loongarch_is_elem_duplicate` classify constant selector patterns for LASX vector permutes.
- `loongarch_expand_vec_perm_const` implements the backend-specific constant vector permutation expansion. It delegates 128-bit vectors to LSX shuffle expansion, tries direct `vec_select`/`vec_concat` expansion, immediate-set shuffles, even/odd shuffles, interleaves, duplicate quads, extraction, and single-element broadcasts.
- `loongarch_vectorize_vec_perm_const` is the `TARGET_VECTORIZE_VEC_PERM_CONST` hook. It normalizes operands into registers, builds `expand_vec_perm_d`, classifies one-vector versus two-vector selectors, performs testing-only sequence generation, and retries with the original two-vector permutation when folding equal operands into one vector failed.

Vector operation APIs:

- `loongarch_cpu_sched_reassociation_width` and `loongarch_sched_reassociation_width` implement `TARGET_SCHED_REASSOCIATION_WIDTH`, returning wider reassociation for supported vector modes and floating operations on known tunes.
- `loongarch_expand_vector_extract` emits extraction from vector registers. LASX `V32QI` and `V16HI` are recursively narrowed to LSX half vectors when the element is in the upper half; generic extraction uses `VEC_SELECT` plus zero/sign extension annotations.
- `emit_reduc_half` shifts or permutes the upper half of a vector down for reduction steps across LSX/LASX integer and floating modes.
- `loongarch_expand_vector_reduc` performs a tree-style reduction by repeatedly generating a shifted half vector and applying the supplied binary RTL pattern.
- `loongarch_expand_vec_unpack` expands signed/unsigned integral vector unpack operations, using LASX high-half swap plus low unpack for 256-bit modes and LSX interleave with sign masks for 128-bit modes.
- `loongarch_lsx_vec_parallel_const_half` builds a `PARALLEL` selector for the low or high half of a vector.
- `loongarch_constant_elt_p`, `loongarch_gen_const_int_vector_shuffle`, `loongarch_expand_vector_group_init`, `loongarch_expand_vector_init_same`, and `loongarch_expand_vector_init` support vector constant and mixed scalar initialization for LSX/LASX modes.
- `loongarch_hard_regno_caller_save_mode` returns a precise caller-save mode when known, otherwise asks `choose_hard_reg_mode`.

Vector compare and conditional APIs:

- `loongarch_expand_lsx_cmp` lowers integer and floating vector comparisons, normalizing unsupported comparison directions, forcing constants into registers when needed, and inverting `NE` through `EQ` plus bitwise NOT.
- `loongarch_expand_vec_cond_expr` expands vector conditionals from a comparison expression into either a direct mask result or bitselect expression over integer vector subregs.
- `loongarch_expand_vec_cond_mask_expr` performs the same select operation when the mask result is already available.
- `loongarch_expand_vec_cmp` is a thin wrapper for integer vector compare expanders.

Scalar, ABI, and math helper APIs:

- `loongarch_promote_function_mode` implements function argument/return promotion, including libcalls with `type == NULL_TREE`.
- `loongarch_starting_frame_offset` returns the outgoing-argument area offset when frames grow upward.
- `loongarch_build_const_vector` and `loongarch_build_signbit_mask` build scalar/vector constants used by floating sign-bit operations.
- `loongarch_emit_swrsqrtsf` emits reciprocal square-root or square-root approximations using estimate instructions plus one Newton-Raphson refinement.
- `loongarch_emit_swdivsf` emits approximate single-precision division using reciprocal estimate plus refinement.
- `loongarch_builtin_support_vector_misalignment` implements the vectorizer misalignment hook, restricting strict-alignment LSX/LASX accesses when no misaligned move optab exists or alignment is unknown.
- `loongarch_gen_stepped_int_parallel` builds stepped integer `PARALLEL` selectors.
- `loongarch_c_mode_for_floating_type`, `loongarch_c_mode_for_suffix`, and `loongarch_bitint_type_info` define long-double, literal suffix, and `_BitInt` mode behavior.
- `loongarch_optab_supported_p` gates `rsqrt_optab` on speed optimization and unsafe finite math.
- `loongarch_asm_code_end` emits verbose assembly comments describing selected CPU/tune/base ISA and selected feature predicates.
- `loongarch_compute_pressure_classes` exposes `GENERAL_REGS`, `FP_REGS`, and `FCC_REGS` to register-pressure computation.

Function multiversioning APIs:

- `loongarch_can_inline_p` rejects unsafe inlining across incompatible target options, ISA evolution bits, SIMD levels, code models, and versioned/non-versioned callers, with an `always_inline` exception after architectural compatibility checks.
- `loongarch_process_target_version_attr` validates and applies `target_version` attributes, accepting `"default"` and parsing feature/priority strings before passing only the option portion to `loongarch_process_target_attr`.
- `loongarch_option_valid_version_attribute_p` saves/restores global target options while validating `target_version`, merges with existing function-specific target options, runs option override, and installs a new target option node on the function decl.
- `loongarch_get_function_versions_dispatcher` creates an IFUNC dispatcher declaration for a version chain, links dispatcher version info to the default chain, and stores the dispatcher resolver on every version.
- `loongarch_mangle_decl_assembler_name` appends `.default` or a sanitized `target_version` suffix to versioned function assembler names.
- `get_suffixed_assembler_name` strips an existing `.default` suffix from a default version assembler name, then appends a requested suffix.
- `get_feature_mask_for_version` extracts the `target_version` feature mask and optional priority vector for a function version.
- `loongarch_check_target_clone_version` validates `target_clones` version strings.
- `add_condition_to_bb`, `dispatch_function_versions`, `make_resolver_func`, and `loongarch_generate_version_dispatcher_body` build the IFUNC resolver function and its GIMPLE basic-block chain.
- `loongarch_option_same_function_versions` compares parsed feature masks for version equivalence.

Assembly and target registration APIs:

- `loongarch_output_asm_load_canary` emits an unsplittable sequence that materializes and optionally loads the stack canary address/value, choosing `la.global`/`la.local` aliases or explicit relocations based on `la_opt_explicit_relocs` and symbol classification.
- Lines 12200-12517 bind a large set of GCC target hooks to LoongArch implementations, including option handling, address legitimacy, scheduling, ABI, vectorization, builtins, reload, shrink wrapping, attributes, ASAN shadow offset, function multiversioning, and final `targetm` initialization.

## Control Flow

The permutation flow first attempts the most direct forms. `loongarch_vectorize_vec_perm_const` reduces the GCC `vec_perm_indices` to a byte selector array, determines whether the selector uses `op0`, `op1`, or both, and folds one-input cases by masking selectors to `nelt - 1`. In testing mode it creates raw pseudo registers and wraps expansion in `start_sequence`/`end_sequence` to prove whether a pattern is supported without emitting code.

`loongarch_expand_vec_perm_const` dispatches 128-bit modes to LSX. For 256-bit LASX modes it tries direct vselect/concat forms, then specialized recognizers. Some recognized patterns immediately emit their own instruction sequences; quad duplicate and extraction remap selectors into a constant integer vector and fall through to `gen_simd_vshuf`; single-element duplicate uses `xvpermi.q` to place the desired 128-bit lane into both halves before `xvrepl128vei.*`.

Vector initialization first inspects all elements, high half, low half, and whether both halves match. For LASX 256-bit modes it may initialize only one half and mirror/merge it, or initialize high and low halves separately and combine them with a LASX merge/permutation. For LSX modes it either broadcasts, builds two floating elements at once with `vilvl`, mirrors matching halves, or inserts differing elements. Without LSX/LASX it only handles all-constant vectors and two-element concatenations.

Vector conditionals are lowered through integer masks. `loongarch_expand_vec_cond_expr` emits the comparison with `loongarch_expand_lsx_cmp`, handles the exact mask-producing case `? -1 : 0`, otherwise converts floating vector operands through integer subregs as needed and emits `(not mask & src2) | (mask & src1)`.

The approximate math helpers emit straight-line RTL. `loongarch_emit_swrsqrtsf` builds constants 0.5 and 1.5, selects scalar or vector estimate UNSPEC codes, optionally masks out the estimate for `sqrt(0.0)`, then emits multiply/FMA refinement. `loongarch_emit_swdivsf` builds 2.0, emits a reciprocal estimate for the divisor, refines it with FMA, and multiplies either by `a` or directly by the reciprocal path when `a` is 1.

Function multiversioning control flow starts with attribute validation on each version, then `loongarch_get_function_versions_dispatcher` finds the default version at the head of the cgraph version chain and creates an IFUNC dispatcher if the target supports IFUNC. `loongarch_generate_version_dispatcher_body` creates the resolver function, gathers all version decls, calls `dispatch_function_versions`, rebuilds cgraph edges, and repairs assembler names. The resolver calls `__init_loongarch_features_resolver`, reads `__loongarch_feature_bits.features`, bitwise-inverts the mask, and appends a reverse-order chain of tests. Each non-default condition returns the address of a version when `(mask_var & feature_mask) == 0`; the default version simply returns its address.

The final target hook block is preprocessor-driven control flow: each `#undef`/`#define` replaces a generic GCC target hook with the LoongArch implementation that earlier chunks or this chunk define. `TARGET_INITIALIZER` then consumes these macros to instantiate `targetm`.

## State And Side Effects

RTL emission side effects dominate the vector and math sections. Helpers allocate pseudos with `gen_reg_rtx`, force operands into registers, emit moves, emit target-specific generated insns, build `CONST_VECTOR` or `PARALLEL` RTX nodes, and use `gcc_unreachable` for unsupported modes.

`loongarch_vectorize_vec_perm_const` mutates the local `expand_vec_perm_d` state: `target`, `op0`, `op1`, `perm`, `nelt`, `one_vector_p`, and `testing_p`. It also may temporarily build and discard an RTL sequence in testing mode.

Vector initialization tracks per-element state in fixed arrays `val[32]`, `val_hi[32]`, and `val_lo[16]`; it computes `nvar`, `hi_nvar`, `lo_nvar`, `all_same`, `hi_same`, `lo_same`, and `half_same` to choose the shortest expansion sequence.

Comparison and conditional expansion depend on the exact RTL constant identities `CONSTM1_RTX` and `CONST0_RTX` in particular modes. They create temporary integer-vector registers and may reinterpret floating vector operands through `simplify_gen_subreg`.

Function attribute validation intentionally mutates global target option state while processing one function. `loongarch_option_valid_version_attribute_p` saves `global_options`/`global_options_set`, restores existing function options or current options, calls option override, builds a target option node, assigns `DECL_FUNCTION_SPECIFIC_TARGET`, and then restores the saved global options.

Function multiversioning mutates GCC tree and cgraph state: it creates dispatcher/resolver `FUNCTION_DECL`s, sets `dispatcher_function`, `definition`, `dispatcher_resolver`, IFUNC attributes, COMDAT/visibility bits, aliases, lowered basic blocks, GIMPLE statements, edges, and assembler names in `symtab`.

`loongarch_output_asm_load_canary` directly emits assembly strings to the output stream through `output_asm_insn`. `loongarch_asm_code_end` writes verbose comments and trailing newlines to `asm_out_file`.

The hook table mutates compilation by binding global `targetm` behavior. Although implemented as macros, the side effect is broad: subsequent GCC target callbacks dispatch into functions from this and earlier chunks.

## Dependencies

This chunk depends on earlier LoongArch backend definitions in the same file:

- `struct expand_vec_perm_d`, `loongarch_expand_lsx_shuffle`, `loongarch_expand_vselect_vconcat`, `loongarch_is_imm_set_shuffle`, `loongarch_expand_vec_perm_even_odd`, `loongarch_expand_vec_perm_interleave`, and earlier cases of `loongarch_expand_vec_perm_1`.
- ISA/tuning globals and predicates such as `la_target`, `ISA_HAS_LSX`, `ISA_HAS_LASX`, `ISA_HAS_FRECIPE`, `TARGET_32BIT`, `STRICT_ALIGNMENT`, `LSX_SUPPORTED_MODE_P`, and `LASX_SUPPORTED_MODE_P`.
- LoongArch helper APIs including `loongarch_emit_move`, `loongarch_emit_binary`, `loongarch_const_vector_same_int_p`, `loongarch_signed_immediate_p`, `loongarch_classify_symbol`, `ssp_operand`, `ssp_normal_operand`, and many target hooks defined before this chunk.
- Function multiversioning parsers and comparators declared outside this chunk, especially `loongarch_parse_fmv_features`, `loongarch_compare_version_priority`, `make_dispatcher_decl`, and `is_function_default_version`.

It also depends on generated machine-description interfaces:

- LASX and LSX pattern emitters such as `gen_lasx_xvpermi_d`, `gen_simd_vshuf`, `gen_lasx_xvrepl128vei_*`, `gen_lsx_vbsrl_*`, `gen_vec_unpack*_lo_*`, `gen_vec_set*`, `gen_lasx_vecinit_merge_*`, `gen_lsx_vreplgr2vr_*`, `gen_lasx_xvreplgr2vr_*`, and many others.
- Optabs and generated insn availability such as `movmisalign_optab` and `CODE_FOR_nothing`.

Generic GCC dependencies include RTL builders and emitters (`rtx`, `machine_mode`, `emit_insn`, `emit_move_insn`, `gen_rtx_*`, `force_reg`, `gen_lowpart`, `simplify_gen_subreg`), tree and GIMPLE builders (`tree`, `build_decl`, `build_function_type_list`, `gimple_build_assign`, `gimple_build_cond`, `split_block`, `make_edge`), cgraph/symtab APIs, target hook macros, diagnostic helpers (`error_at`, `sorry`), math flags (`flag_finite_math_only`, `flag_trapping_math`, `flag_unsafe_math_optimizations`), and wide-int/REAL_VALUE helpers.

## Risks And Edge Cases

- `loongarch_is_extraction_permutation` contains `if (buf != 0 || buf != d->nelt) return false;`. Since `buf` cannot be both `0` and `d->nelt` for normal nonzero vector lengths, this condition appears to reject every selector. The likely intended logic may have been "neither 0 nor nelt"; this should be verified against adjacent chunks/tests before changing.
- `get_feature_mask_for_version` sets `feature_mask = 0ULL` for a default version instead of `*feature_mask = 0ULL`. Because callers often initialize the local mask to zero first, this may be harmless today, but it is a visible pointer-assignment bug risk if reused with a nonzero pointed value.
- The chunk starts mid-function, so correctness of the opening `t1`/`t2` blend path depends on earlier selector clamping, mode normalization, and switch cases outside the chunk.
- LASX permutation semantics are lane-restricted to 128-bit halves. The code has multiple selector remapping paths to emulate GCC's full 512-bit conceptual concat semantics; off-by-half errors can silently generate wrong vector code.
- `loongarch_expand_vec_perm_const` uses `unsigned char` selectors and `MAX_VECT_LEN`; changes to supported vector lengths or element counts could overflow selector storage or fixed local arrays.
- `loongarch_expand_vector_init` has several mode-specific function-pointer tables with intentional fallthrough from LASX to LSX cases. Missing a function pointer for a new mode will surface as null calls or unreachable paths.
- Floating vector initialization handles the first two elements specially using interleave instructions and starts insertion after `i > 1`; duplicate element comparisons must remain aligned with that convention.
- Vector conditional lowering assumes constants have mode-compatible `CONST0_RTX`/`CONSTM1_RTX` forms and uses integer subregs for floating vectors. Mode mismatches here can cause invalid RTL.
- Approximate division/sqrt helpers are only safe under the math flags accepted by `use_rsqrt_p` and related pattern predicates. They explicitly trade IEEE edge-case behavior for speed.
- Function multiversioning resolver generation manipulates lowered CFG manually. Incorrect edge flags, missing `gimple_set_bb`, or wrong reverse-order priority can produce invalid GIMPLE or dispatch the wrong version.
- The resolver tests an inverted feature mask and branches on equality to zero. This is subtle: feature mask semantics from `loongarch_parse_fmv_features` must stay consistent with `__loongarch_feature_bits.features`.
- The `target_version` option processing temporarily restores and overwrites global options. Early returns or future edits could leak target state across function declarations.
- `loongarch_output_asm_load_canary` notes that the assembly cannot be split for security. Any scheduler-visible rewrite or pattern split around this sequence could weaken stack protector assumptions.
- The final hook table is high blast radius. A wrong macro binding can redirect generic GCC behavior for all LoongArch compilation, not just the local feature being edited.

## Unresolved Cross-Chunk References

- Earlier chunk context is needed for the full `loongarch_expand_vec_perm_1` control flow, including initial mode cases and selector clamping before line 9368.
- Earlier vector permutation helpers define the behavior of `loongarch_expand_lsx_shuffle`, direct `vec_select`/`vec_concat` expansion, immediate-set shuffles, even/odd shuffles, and interleave expansion.
- Many hooks registered at the end are implemented before this chunk: option override/save/restore, address legitimacy, scheduling, ABI argument handling, builtins, reload, shrink wrapping, ASAN, attributes, and cost modeling.
- Generated pattern functions come from LoongArch `.md` files, not this source file; their operand constraints and exact instruction semantics must be checked there for instruction-level changes.
- Function multiversioning feature parsing and priority comparison are declared in `loongarch-protos.h` and referenced here but not defined in this chunk. The parser's mask/priority contract is required to validate resolver ordering and `target_clones` behavior.
- Runtime symbols `__init_loongarch_features_resolver` and `__loongarch_feature_bits` are assumed to exist with hidden visibility and a `features` field layout compatible with the generated resolver.

