# Research: sources/gcc/gcc/function.h

## Purpose

`sources/gcc/gcc/function.h` declares GCC's per-function state container and the public interface for the function-expansion/runtime frame management layer implemented in `function.cc`. It is the contract between front ends, RTL expansion, target hooks, and later RTL passes for:

- tracking the current function via `cfun`
- describing per-function mutable state such as CFG, GIMPLE body, EH, stack usage, debug/type metadata, and ABI-sensitive flags
- exposing APIs for stack slot allocation, parameter placement, virtual-register instantiation, block numbering/reordering, function context switching, and prologue/epilogue handling

In practice this header is the place where GCC centralizes "what exists for one function" and "which operations other subsystems can request from the function-expansion layer".

## Important APIs And Data Structures

### Core state records

- `sequence_stack` records nested RTL emission sequences saved by `start_sequence`.
- `emit_status` owns per-function RTL emission state such as register number capacity, label numbering, current instruction UIDs, and the active/saved insn chains.
- `expr_status` stores deferred stack-pop bookkeeping, stack-pointer delta, builtin save/apply values, and forced labels.
- `rtl_eh` holds RTL-side exception handling state like EH return temporaries, SJLJ data, and call-site tables.
- `varasm_status` tracks per-function constant-pool/deferred-constant state.
- `frame_space` models free holes in the frame that can be reused for alignment-sensitive stack slots.
- `stack_usage` records static stack size, dynamic stack usage bounds, pushed outgoing space, and optional callgraph/dynamic-allocation reporting vectors.
- `function` is the main per-function object. It combines middle-end state (`cfg`, `gimple_body`, `gimple_df`, loops), front-end/runtime expansion state (`decl`, `static_chain_decl`, `nonlocal_goto_save_area`, `local_decls`), target/language attachments (`machine`, `language`), debug/type metadata (`used_types_hash`, `fde`, range query), pass bookkeeping, and many ABI/codegen flags such as `returns_struct`, `stdarg`, `calls_alloca`, `tail_call_marked`, and `split_basic_blocks_after_reload`.

### Global/current-function interfaces

- `extern struct function *cfun;` is the active function object.
- `set_cfun`, `push_cfun`, `pop_cfun`, `push_function_decl`, `pop_function_decl`, `push_function_context`, and `pop_function_context` are the supported context-switching APIs. The macro redefining `cfun` as non-lvalue intentionally forces callers through these helpers.
- `get_next_funcdef_no` and `get_last_funcdef_no` expose function numbering.

### Stack/frame and temporary allocation APIs

- `get_frame_size`, `frame_offset_overflow`, and `spill_slot_alignment` expose frame sizing and safety checks.
- `assign_stack_local_1`, `assign_stack_local`, `assign_stack_temp_for_type`, `assign_stack_temp`, and `assign_temp` cover explicit local stack slots, reusable temp slots, and register-or-memory temp allocation.
- `update_temp_slot_address`, `preserve_temp_slots`, `free_temp_slots`, `push_temp_slots`, `pop_temp_slots`, and `init_temp_slots` manage temp-slot lifetime across nested evaluation scopes.
- `get_stack_dynamic_offset` exposes the ABI-dependent offset used for dynamic stack allocations.

### Entry-state and virtual-register APIs

- `get_hard_reg_initial_reg`, `get_hard_reg_initial_val`, `has_hard_reg_initial_val`, `emit_initial_value_sets`, and `initial_value_entry` let passes preserve hard-register entry values in pseudos.
- `instantiate_decl_rtl` and the `virtuals_instantiated` global support the transition from virtual stack/address registers to real frame/arg/stack registers.

### Parameter and function lifecycle APIs

- `aggregate_value_p` and `use_register_for_decl` are key policy queries used by expansion and ABI handling.
- `gimplify_parameters` and `locate_and_pad_parm` bridge front-end parameter trees to ABI-aware RTL/GIMPLE lowering.
- `allocate_struct_function`, `push_struct_function`, `push_dummy_function`, `pop_dummy_function`, `init_dummy_function_start`, `init_function_start`, `expand_function_start`, `stack_protect_epilogue`, `thread_prologue_and_epilogue_insns`, and `expand_function_end` define the function expansion lifecycle.

### CFG/block and epilogue/prologue helpers

- `reorder_blocks`, `clear_block_marks`, `blocks_nreverse`, `block_chainon`, and `number_blocks` manipulate lexical block trees after RTL expansion.
- `maybe_copy_prologue_epilogue_insn`, `prologue_contains`, `epilogue_contains`, `prologue_epilogue_contains`, `record_prologue_seq`, `record_epilogue_seq`, `set_return_jump_label`, and `reposition_prologue_and_epilogue_notes` support later CFG/RTL transformations that must preserve prologue/epilogue identity.

### Type/callgraph side channels

- `add_local_decl` lets other code register extra local declarations that must later participate in RTL instantiation/debug handling.
- `record_final_call` and `record_dynamic_alloc` feed `stack_usage` callgraph info.
- `used_types_insert`, `types_used_by_var_decl_insert`, `types_used_by_vars_hash`, and `types_used_by_cur_var_decl` accumulate type references needed for debug info emission.

## Control Flow

This header mostly defines contracts rather than executable flow, but it implies a consistent lifecycle:

1. A `function` object is allocated and becomes `cfun`.
2. Expansion start APIs initialize RTL emission state, parameter/result placement, temp slots, stack usage accounting, and current target options.
3. During expansion, clients allocate locals/temps, query whether values should live in registers or memory, and add local/type/callgraph metadata.
4. A later pass instantiates virtual registers and threads prologue/epilogue RTL into the CFG.
5. End-of-function helpers finalize return handling, stack protection, stack usage, and clean up per-function state.

The `function` bitfields show many decision points that influence this flow: aggregate return handling, `stdarg`, `calls_alloca`, `tail_call_marked`, EH behavior, debug marker policy, and whether post-reload CFG surgery is required.

## Dependencies

The header depends on GCC's core IR and GC infrastructure rather than standalone C++ abstractions:

- tree/GIMPLE state via `tree`, `gimple_seq`, `gimple_df`
- RTL state via `rtx`, `rtx_insn`, machine modes, edges/basic blocks
- garbage-collected containers via `vec`, `hash_table`, `hash_set`, `GTY`
- target and language extension points through `machine_function`, `language_function`, and later target hook calls from the implementation
- debug/unwind integration via `dw_fde_node`, type-use tables, and block numbering contracts

Because many declarations are ABI-sensitive and target-dependent, callers must expect behavior to vary with target macros/hooks rather than purely with the source-language tree type.

## Integration Points

- Front ends attach `FUNCTION_DECL`s to `struct function`, populate parameters/results, and may use nested-function context helpers.
- RTL expansion uses the stack/temp APIs and `use_register_for_decl`/`aggregate_value_p` decisions.
- Target back ends provide machine-specific per-function state and define behavior behind many declared operations, especially parameter placement, prologue/epilogue generation, and stack alignment.
- Debug/unwind subsystems consume `fde`, block numbering/reordering, and used-type tracking.
- Later RTL passes query prologue/epilogue identity and use `virtuals_instantiated` state when working with frame references.

## Risks

- `cfun` is global mutable state; misuse of direct context switching would corrupt optimization options, target state, or current decl associations. The non-lvalue macro reduces but does not eliminate this risk.
- Many APIs are valid only in a specific phase. For example, stack slot reuse and virtual-register assumptions change once `virtuals_instantiated` flips.
- The `function` struct is dense and cross-cutting. Adding flags or fields without clear lifecycle ownership risks stale state between parsing, expansion, RTL passes, and cleanup.
- ABI-dependent helpers like parameter placement and aggregate return classification can silently diverge across targets, so callers must not assume a language-only rule.
- Debug/type side channels (`local_decls`, used-types tables, block numbering) are easy to miss; forgetting to register data can produce incomplete debug/unwind output rather than obvious compile failures.

## Test/Build Signals

- This header is part of GCC's core compilation pipeline; breakage typically surfaces as compile-time type errors across many translation units rather than isolated unit tests.
- High-signal integration paths include function entry/exit expansion, nested functions, varargs, aggregate returns, stack-protected functions, EH-return paths, and debug-info generation.
- If this contract drifts from `function.cc`, likely symptoms are bootstrap failures, target-specific codegen regressions, broken debug info, or ICEs during RTL expansion/passes.
