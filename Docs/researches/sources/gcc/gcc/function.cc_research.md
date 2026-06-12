# Research: sources/gcc/gcc/function.cc

## Purpose

`sources/gcc/gcc/function.cc` implements GCC's function-wide RTL expansion layer. It owns the transition from front-end tree/GIMPLE function state into RTL-level stack layout, parameter/result locations, virtual-frame references, and entry/exit code. It also provides later RTL passes that finalize function structure, such as virtual-register instantiation, prologue/epilogue threading, call-used register zeroing, and inline-asm constraint repair.

This file is effectively the implementation backbone for per-function low-level code generation after front ends have formed a `FUNCTION_DECL` and before later machine-dependent RTL passes finish the function.

## Important APIs And Data Structures

### Global state and caches

- `cfun`, `funcdef_no`, and `init_machine_status` hold the active function, numbering state, and target-specific function-state factory.
- `prologue_insn_hash` and `epilogue_insn_hash` track which RTL insns belong to entry/exit sequences so later duplication/scheduling can preserve note placement and liveness semantics.
- `function_context_stack` and `cfun_stack` maintain nested-function and generic function switching stacks.

### Stack-local and temp-slot subsystem

- `assign_stack_local_1` is the core frame-slot allocator. It computes alignment, reuses recorded frame holes when allowed, updates `frame_offset`, records padding slack, materializes either virtual-stack-based or frame-pointer-based MEM RTXes, and checks overflow.
- `temp_slot` plus `avail_temp_slots`, `used_temp_slots`, `temp_slot_address_table`, and `n_temp_slots_in_use` implement reusable temporary stack slots keyed by size/alignment/type-conflict rules and scoped by `temp_slot_level`.
- `assign_stack_temp_for_type`, `assign_stack_temp`, `assign_temp`, `preserve_temp_slots`, `free_temp_slots`, and `combine_temp_slots` manage creation, reuse, widening/splitting, and lifetime preservation of temporaries across nested statement-expression scopes.

### Entry-state and virtual-register subsystem

- `initial_value_struct` and helpers preserve function-entry hard-register values in pseudos.
- `instantiate_new_reg`, `instantiate_virtual_regs_in_rtx`, `instantiate_virtual_regs_in_insn`, `instantiate_decl_rtl`, `instantiate_decls`, and `instantiate_virtual_regs` replace virtual frame/arg/cfa registers with concrete hard registers plus offsets, rewrite insns to stay recognizably valid, and then mark `virtuals_instantiated = 1`.
- `pass_instantiate_virtual_regs` exposes this stage as an RTL pass.

### Parameter assignment subsystem

- `aggregate_value_p` decides whether values must be returned indirectly or in memory according to language properties, target ABI hooks, and available call-clobbered return registers.
- `use_register_for_decl` decides whether a declaration should live in a pseudo or in stack memory, taking debug quality, addressability, optimization level, float-store, by-reference parameters, and tail-call constraints into account.
- `assign_parm_data_all` and `assign_parm_data_one` carry per-function and per-parameter state.
- `assign_parms_*` helpers implement ABI-aware incoming parameter lowering: augmenting hidden result pointers, splitting complex arguments, classifying pass-by-reference, locating stack slots, performing register/memory conversions, constructing stack copies, and reassembling split complex arguments.
- `gimplify_parameters` mirrors part of this logic earlier at GIMPLE level for variable-sized/reference-copied parameters.
- `locate_and_pad_parm`, `pad_to_arg_alignment`, and `pad_below` are the generic offset/padding engine used by parameter layout.

### Function/context lifecycle

- `push_function_context`/`pop_function_context` manage nested-function RTL context stacks.
- `set_function_decl`, `set_cfun`, `push_cfun`, `pop_cfun`, `push_function_decl`, and `pop_function_decl` switch current function state while also updating optimization options and target hooks.
- `allocate_struct_function` allocates and initializes `struct function`, links it to the `FUNCTION_DECL`, relayouts parms/result after per-function options are active, derives flags such as `returns_struct` and `stdarg`, and optionally allocates stack-usage tracking.
- `prepare_function_start`, `init_function_start`, `expand_function_start`, `expand_function_end`, `push_dummy_function`, and `expand_dummy_function_end` implement the executable function-lifecycle transitions.

### CFG/block and entry/exit code

- `reorder_blocks` and its helpers rebuild lexical block trees from RTL block notes, including fragment duplication when one logical block spans multiple address ranges.
- `stack_protect_epilogue` emits the late stack-canary check and failure call.
- `make_split_prologue_seq`, `make_prologue_seq`, `make_epilogue_seq`, `thread_prologue_and_epilogue_insns`, and `reposition_prologue_and_epilogue_notes` build target hooks into explicit RTL, shrink-wrap them, insert them on CFG edges, and repair note placement after scheduling.
- `gen_call_used_regs_seq` and `pass_zero_call_used_regs` insert return-path register zeroing driven by command-line options or attributes.
- `match_asm_constraints_1`, `match_asm_constraints_2`, and `pass_match_asm_constraints` rewrite problematic inline-asm operand relationships before reload/LRA.

### Side-channel metadata

- `generate_setjmp_warnings` warns for arguments/locals that may be clobbered by `longjmp`/`vfork`.
- `used_types_insert`, `types_used_by_var_decl_insert`, `record_final_call`, and `record_dynamic_alloc` feed debug-info and callgraph/stack-usage side data.

## Control Flow

### High-level lifecycle

1. `allocate_struct_function` creates and initializes `cfun`, binds it to the `FUNCTION_DECL`, invokes target option switching, relayouts parm/result decls, and sets ABI-sensitive flags.
2. `prepare_function_start` resets RTL expansion state: temp slots, emit/expr/varasm state, profiling defaults, frame-pointer assumptions, and register-instantiation state.
3. `expand_function_start` chooses result storage, calls `assign_parms`, installs static chain handling, emits the function-begin note, handles nonlocal-goto save areas, and sets up profiling/stack-check anchors.
4. During statement expansion, the file's stack-temp and stack-local helpers allocate storage and preserve temp lifetimes.
5. `expand_function_end` finalizes stack probing, return label emission, EH-return handling, stack protector checks, copying pseudo/named return values into actual ABI return registers, struct-return register setup, clobber/use annotations, alloca restoration, and exit-path bookkeeping.
6. `pass_instantiate_virtual_regs` later scans RTL and declarations to replace virtual frame/arg registers with concrete hard-register references.
7. `rest_of_handle_thread_prologue_and_epilogue` and `thread_prologue_and_epilogue_insns` insert target-generated prologue/epilogue RTL on CFG edges, run shrink-wrapping, update DF info, and finalize stack-usage output.
8. Late RTL utility passes repair asm constraints, zero call-used registers, and support note/prologue/epilogue tracking.

### Parameter flow

`assign_parms` is a major control-flow hub:

- initialize cumulative-args state
- synthesize hidden result pointer and split complex parms if ABI requires
- for each parm: derive nominal/passed modes, query ABI hooks for incoming location, compute stack slot/padding, record incoming RTL, decide block/register/stack residence, emit conversions/copies, and advance ABI state
- emit deferred conversion sequences only after hard-register values are safe to overwrite
- finalize arg-area size, pretend args, return pop semantics, stdarg info, and result RTL

This organization lets front-end decls remain tree-centric while codegen follows target ABI decisions exactly.

### Virtual-register instantiation flow

`instantiate_virtual_regs` computes concrete offsets for incoming args, local vars, dynamic allocations, outgoing args, and CFA, then walks all RTL insns:

- debug binds get recursive RTX rewriting
- regular insns go through `instantiate_virtual_regs_in_insn`, which special-cases sets involving virtual regs, validates operands against recognizer predicates, forces replacement registers when needed, and rechecks asm constraints
- declaration RTLs and value expressions are instantiated afterward for debug consistency

The pass intentionally delays this work until RTL generation is complete so earlier expansion can use symbolic virtual frame registers.

## Dependencies

This implementation sits at the center of GCC's back end and depends heavily on:

- RTL infrastructure: `emit-rtl`, `recog`, `cfgrtl`, `rtl-iter`, `df`, CFG builders/cleanup, shrink-wrapping, scheduling-facing note conventions
- tree/GIMPLE infrastructure: tree decls/types, gimplify helpers, SSA metadata, range queries, language hooks
- target hooks/macros: parameter ABI, return ABI, stack alignment, stack probing, prologue/epilogue generation, split stack, static chain, stack protection, zeroing of call-used regs
- exception/debug/unwind systems: SJLJ hooks, FDE/CFA handling, lexical block trees, used-type recording
- callgraph/stack-usage reporting infrastructure through `stack_usage`, `record_final_call`, and `record_dynamic_alloc`

The file is therefore highly target-sensitive and assumes many target macros/hooks are coherent with each other.

## Integration Points

- Front ends enter through `allocate_struct_function`, `init_function_start`, `expand_function_start`, `gimplify_parameters`, and `expand_function_end`.
- Targets integrate through `targetm.calls.*`, `targetm.gen_prologue`, `targetm.gen_epilogue`, stack protector hooks, split-stack hooks, zero-call-used-reg hooks, and machine-function initialization.
- RTL passes consume the exported pass constructors: `make_pass_instantiate_virtual_regs`, `make_pass_leaf_regs`, `make_pass_thread_prologue_and_epilogue`, `make_pass_late_thread_prologue_and_epilogue`, `make_pass_zero_call_used_regs`, and `make_pass_match_asm_constraints`.
- CFG, DF, and scheduling infrastructure rely on the prologue/epilogue hashing and note-repositioning helpers to keep entry/exit semantics stable after code motion and block splitting.
- Debug/unwind consumers rely on instantiated decl RTL, block reordering, used-type tables, and accurately placed prologue/epilogue notes.

## Risks

- This file mixes generic policy with target-specific ABI hooks. Subtle hook mismatches can produce silent calling-convention bugs rather than immediate assertions.
- Stack-slot and temp-slot reuse is phase-sensitive. Reusing a slot after `virtuals_instantiated`, or failing to preserve a temp across statement-expression boundaries, can create aliasing or lifetime corruption.
- `assign_parms` is complex and stateful; mistakes in deferred conversions, partial-register/stack args, or hidden result pointer handling can break varargs, debug info, or tail calls in target-specific ways.
- `instantiate_virtual_regs_in_insn` rewrites insns while trying to preserve recognizability. Incorrect operand validation or fallback register forcing can lead to reload failures or `fatal_insn_not_found`.
- Prologue/epilogue threading depends on CFG shape, shrink-wrapping, and note/hash maintenance. If those drift apart, later liveness, unwind info, or schedulers can mis-handle exit paths.
- Several warnings and metadata paths are best-effort side channels (`setjmp` warnings, used-types, callgraph data). Missing integration here may not fail bootstrap but degrades diagnostics, debug info, or reports.

## Test/Build Signals

- Breakage here is likely to surface during GCC bootstrap or target test suites rather than isolated unit tests.
- High-value regression signals include:
  - varargs and partial-register argument tests
  - aggregate/complex return ABI tests
  - nested functions and static chain handling
  - `alloca`, stack protector, split stack, and stack-clash probing paths
  - EH-return and SJLJ unwind cases
  - debug-info quality tests involving block scopes and instantiated decl RTL
  - inline asm reload/LRA tests with matching and hard-register constraints
  - zero-call-used-regs attribute/flag coverage
- Because the file registers several RTL passes, failures can manifest late as DF inconsistencies, CFG cleanup regressions, reload failures, or incorrect assembly rather than direct compile-time errors in this file alone.
