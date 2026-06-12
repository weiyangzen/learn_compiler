# Chunk Research: chunk_e23567d1f9bb_0002

Source: `sources/linux/kernel/bpf/verifier.c`
Line range: 8671-17317

## Scope Note

This chunk starts mid-function in the helper argument checker and ends mid-way through `reg_type_mismatch_ok()`. It covers the verifier's call handling and a large portion of instruction semantics: helper calls, BPF-to-BPF calls, callback setup/return, kfunc argument and return modeling, scalar and pointer ALU tracking, conditional jump refinement, LD_IMM/LD_ABS handling, program return-code validation, fastcall pattern detection, and scalar id cleanup.

## APIs And Entry Points

- `bpf_allow_tail_call_in_subprogs()` exposes whether tail calls can be mixed with subprograms, depending on JIT request and JIT support.
- `bpf_get_helper_proto()` fetches helper prototypes through `env->ops->get_func_proto`.
- `check_helper_call()` is the main helper-call verifier path for prototype validation, argument checking, callback dispatch, reference release/acquire handling, return register construction, map compatibility checks, helper side effects, and packet-pointer invalidation.
- `map_set_for_each_callback_args()` is an exported callback-argument initializer used by map implementations.
- `bpf_fetch_kfunc_arg_meta()` resolves allowed kfunc metadata and initializes `struct bpf_kfunc_call_arg_meta`.
- `bpf_helper_stack_access_bytes()` and `bpf_kfunc_stack_access_bytes()` summarize stack memory read/write sizes for helper/kfunc arguments, returning signed sizes to distinguish reads, writes, no access, and unknown.
- `bpf_is_kfunc_pkt_changing()` reports packet-data-changing kfuncs, currently `bpf_xdp_pull_data`.
- `check_kfunc_call()` is the main kfunc verifier path.
- `check_alu_op()`, `check_cond_jmp_op()`, `check_ld_imm()`, `check_ld_abs()`, and `check_return_code()` implement major instruction-class validation.
- `bpf_verifier_inlines_helper_call()`, `bpf_get_call_summary()`, `mark_fastcall_patterns()`, `adjust_btf_func()`, and `bpf_clear_singular_ids()` support later verifier/fixup stages.

## Helper Call Flow

The chunk first finishes helper argument validation, then defines `may_update_sockmap()` and `check_map_func_compatibility()`. Compatibility is checked from both directions: map type restricts helpers, and selected helper IDs restrict map types. It special-cases prog arrays, perf arrays, ring/user ring buffers, stack traces, cgroup maps, dev/cpu/xsk maps, map-in-map, sockmap/sockhash, storage maps, queues/stacks, bloom filters, and instruction arrays. Sockmap update/delete is allowed only in specific program/attach contexts.

Helper prototype sanity is guarded by `check_func_proto()`:

- raw memory mode is limited to one argument;
- `ARG_PTR_TO_MEM` arguments must be correctly paired with size arguments unless fixed-size metadata is present;
- memory arguments must declare read/write flags;
- BTF-id metadata must match the argument kind.

`check_helper_call()` resolves the prototype, checks GPL and helper-specific `allowed()` policy, rejects sleepable helpers in non-sleepable contexts, validates each argument through earlier chunk code, records map/key metadata for fixups, initializes raw stack-write slots, and then handles helper-specific behavior:

- releasing dynptr/reference/kptr-xchg arguments;
- enforcing no resource leaks before `tail_call` or `LD_ABS/IND`-like exits;
- pushing callback verification for `for_each_map_elem`, timers, `find_vma`, `bpf_loop`, and user ringbuf drain;
- validating `snprintf` format strings;
- disallowing unsupported dynptr sources or cgroup LSM retval edits;
- recording dynptr IDs/ref IDs for `dynptr_data`;
- marking skb/xdp dynptr writes as packet-data changes;
- tracking per-cpu allocated pointer returns.

After a helper call, caller-saved registers are invalidated, R0 is modeled based on `fn->ret_type`, nullable returns get fresh IDs, acquire helpers create reference states, dynptr/pointer-cast returns inherit metadata, return scalar ranges are refined for selected helpers, map/helper compatibility is checked, callchain buffer allocation is requested for stack helpers, and packet pointers are cleared when helper semantics can move packet data. Tail calls inside subprograms fork the fall-through path and prepare a synthetic function exit.

## Function And Callback Calls

`setup_func_entry()` allocates the next call frame, initializes callee state, invokes a supplied callee-state callback, and advances `curframe`. `btf_check_func_arg_match()` and `btf_check_subprog_call()` compare caller register states against subprogram BTF argument metadata, supporting scalar, context pointer, memory pointer, dynptr, arena, BTF-ID pointer, and untrusted pointer cases. Failed BTF matching marks subprogram BTF info unreliable except for verifier bugs.

`check_func_call()` handles direct BPF-to-BPF calls. Global subprogram calls are assumed valid after BTF checks, are forbidden while holding locks, and reject calls to sleepable globals from non-sleepable contexts. Global calls mark the subprogram for later verification, clear caller-saved regs, and model R0 as unknown scalar for non-void returns. Static calls allocate a callee frame and redirect `insn_idx` to the subprogram start.

`push_callback_call()` handles helper/kfunc callbacks. It verifies callback function BTF when possible, marks subprogram metadata (`is_cb`, `is_async_cb`), validates that the caller is a callback-calling helper/kfunc, pushes either an async callback state or a regular callback state, and installs callback-specific register state. Callback setup helpers in this chunk cover map iteration, loop callbacks, timers/workqueues/task-work, `find_vma`, user ringbuf dynptr callbacks, and rbtree insert comparison callbacks. `prepare_func_exit()` validates callback return ranges, rejects returning stack pointers, copies R0 to caller for normal calls, returns to callsite for callbacks, frees callee state, and widens imprecise scalars on callback convergence.

## Reference, Lock, RCU, And Resource State

The chunk manipulates verifier state across `env->cur_state`, `struct bpf_func_state`, register metadata, stack spill metadata, and acquired reference arrays:

- `release_reference_nomark()` removes a `REF_TYPE_PTR` acquired reference without touching registers.
- `release_reference()` also invalidates all registers sharing `ref_obj_id`.
- `invalidate_non_owning_refs()` invalidates non-owning reference registers.
- `check_reference_leak()` rejects lingering acquired refs at program/exception exit, with a struct_ops exception for returning a referenced kptr.
- `check_resource_leak()` combines reference, spin lock, IRQ, RCU, and preempt-disabled region checks.
- `ref_set_non_owning()` and `ref_convert_owning_non_owning()` convert owning allocated-object refs into non-owning refs while preserving required lock context.
- `check_reg_allocation_locked()` ensures graph-root operations are protected by a lock in the same allocation as the map value or allocated object.
- `process_irq_flag()` tracks stack-stored IRQ flags for local IRQ save/restore and resource-spin-lock irqsave variants.

Sleepability is checked through `in_sleepable_context()` and `non_sleepable_context_description()`, which consider active RCU, preempt, spin lock, and IRQ-disabled regions as well as program sleepability. Kfuncs for `bpf_rcu_read_lock/unlock` and `bpf_preempt_disable/enable` update per-state counters, and RCU unlock strips `MEM_RCU` into untrusted pointers when the last active RCU lock is released.

## Kfunc Classification And Call Flow

The chunk defines the special kfunc ID table and a large classifier layer based on BTF parameter suffixes and BTF pointer target types. Recognized suffix conventions include `__k`, `__ign`, `__map`, `__alloc`, `__uninit`, `__refcounted_kptr`, `__nullable`, `__str`, `__irq_flag`, `__sz`, and `__szk`. Recognized structural pointer arguments include dynptr, iter, list/rbtree head/node, timer, workqueue, task work, resource spin lock, program aux, map, callback, context, memory, refcounted kptr, and null.

`check_kfunc_args()` loops over BTF parameters and validates each register. It enforces scalar constants, return-buffer size annotations, nullable rules, trusted/RCU/reference requirements, release-argument tracking, exact stack/memory sizes, dynptr initialization/clone/discard semantics, iterator construction, list/rbtree graph rules under locks, map/workqueue/task-work map identity, timer fields, IRQ flag stack state, and resource spin lock operation type. It also skips ignored and implicit arguments.

`check_special_kfunc()` handles return modeling for special vmlinux kfuncs:

- `bpf_obj_new` and `bpf_percpu_obj_new` allocate typed local objects from program BTF, validate struct/scalar-only constraints, initialize allocator state, and set R0 as `PTR_TO_BTF_ID | MEM_ALLOC` with optional `MEM_PERCPU`.
- `bpf_refcount_acquire` returns an allocated object typed from the argument.
- list/rbtree node-returning APIs create graph-node register state.
- `bpf_cast_to_kern_ctx` and `bpf_rdonly_cast` model trusted/untrusted typed memory.
- dynptr slice APIs return memory pointers with dynptr IDs, readonly/write flags, packet access checks, and possible nullable returns.

`check_kfunc_call()` fetches metadata, handles failed-lock-acquire branch creation for resource spin locks, rejects unexpected `__bpf_trap`, enforces capabilities for destructive kfuncs, checks sleepability, validates arguments, pushes callbacks for rbtree add/workqueue/task-work APIs, updates RCU/preempt state, rejects RCU-protected calls outside RCU critical sections, releases references, converts inserted graph nodes to non-owning refs, handles `bpf_throw` exception exits, clears caller-saved registers, models scalar/pointer/void returns from BTF, attaches acquired reference IDs, processes iterator-next state, records `call_session_cookie`, and routes `bpf_throw` into `process_bpf_exit_full()`.

## ALU And Pointer Arithmetic

Pointer arithmetic is handled by `adjust_ptr_min_max_vals()`. It rejects 32-bit pointer arithmetic, nullable pointer arithmetic, unsupported pointer kinds, invalid offsets, pointer bitwise operations, scalar-minus-pointer, and stack-pointer subtraction. It permits selected pointer bases such as context, map value/key, stack, packet/meta, TP buffer, BTF ID, memory, buffer, function, dynptr, and limited zero arithmetic on const map/flow pointers. For packet pointers, variable arithmetic creates new IDs and clears range metadata when safety can no longer be proven.

Speculation hardening is woven into pointer and scalar ALU:

- `sanitize_val_alu()` marks scalar ALU state for masking unless bypassed.
- `sanitize_ptr_alu()` computes masking direction and bounds for pointer +/- scalar, records fixup metadata in `insn_aux_data`, and can push speculative states with unknownized ALU operands.
- `sanitize_check_bounds()` requires unprivileged pointer arithmetic results to stay in stack/map bounds.

Scalar arithmetic is modeled through paired 32-bit and 64-bit range/tnum helpers for add, sub, mul, unsigned/signed div, unsigned/signed mod, and/or/xor, left/right/arithmetic shifts, and byte swaps. `adjust_scalar_min_max_vals()` only computes precise output when the operator is safe to model, otherwise it marks the destination unknown. It handles BPF division/modulo-by-zero semantics, ALU32 zero extension, and range synchronization.

`adjust_reg_min_max_vals()` dispatches pointer-vs-scalar and scalar-vs-scalar operations, supports arena pointer arithmetic with 32-bit pointer semantics, propagates precision requirements, and maintains linked scalar IDs plus constant deltas for compiler patterns like `r1 = r2; r1 += const; if r2 < ...`.

`check_alu_op()` validates END/NEG/MOV and ordinary ALU instructions, including addr-space casts for arena programs, sign/zero extension moves, partial-copy pointer rejection, immediate scalar assignment, division-by-zero rejection, and shift-width validation.

## Conditional Branches And Range Refinement

`is_branch_taken()` predicts branches using packet-pointer facts, pointer-vs-zero nullness, and scalar range/tnum facts. `simulate_both_branches_taken()` applies refinement to both true and false copies and treats range invariant violations as dead branches. `rev_opcode()` and `flip_opcode()` support reversing branch conditions.

`regs_refine_cond_op()` refines register bounds and tnums for true/false conditional outcomes. It handles equality intersection, inequality edge tightening against constants, bit-test refinement, unsigned comparisons, and signed comparisons in both JMP and JMP32 forms.

`check_cond_jmp_op()` validates conditional jumps, including `BPF_JCOND` may-goto behavior. For predictable branches it follows only the live path and may push the other path for speculative execution. For unknown branches it collects linked scalar registers, pushes the jump target branch, copies refined false/true register states, synchronizes linked registers across branches, propagates nullness for pointer equality/inequality, marks all copies of nullable map/kptr-like pointers as null or not-null, records packet range proofs with `try_match_pkt_pointers()`, and rejects unsupported pointer comparisons.

Packet range helpers include `find_good_pkt_pointers()` and `mark_pkt_end()`. They record that packet pointers sharing an ID have a safe byte range after comparisons against packet end, or that a pointer is at/beyond packet end, enabling later branch prediction.

## Loads And Returns

`check_ld_imm()` validates `BPF_LD_IMM64` and models:

- plain 64-bit scalar immediates;
- pseudo BTF IDs as `PTR_TO_MEM` or `PTR_TO_BTF_ID`;
- pseudo function pointers as `PTR_TO_FUNC`, requiring static BTF function info;
- pseudo map values as `PTR_TO_MAP_VALUE` or arena scalars with map association;
- pseudo map FDs/indices as `CONST_PTR_TO_MAP`.

`check_ld_abs()` allows `BPF_LD_ABS/IND` only for skb-capable program types and when `env->ops->gen_ld_abs` is present. It requires R6 to be readable `PTR_TO_CTX`, rejects use with live resources because generated code may terminate, validates source registers and ctx offset, clears caller-saved registers, models R0 as a 32-bit packet scalar, and in subprograms explores the hidden exit path emitted by `bpf_gen_ld_abs()`.

`return_retval_range()` computes program-type and attach-type return ranges. It covers cgroup, tracing, raw tracepoint, kprobe session, SK lookup, LSM, netfilter, struct_ops, and extension behavior. `program_returns_void()` recognizes LSM, struct_ops, and extension void-return cases. `check_return_code()` ensures the return register is readable, non-pointer unless struct_ops returns a matching referenced kptr, scalar when a restricted range applies, precise, and within the allowed range. It can set `prog->enforce_expected_attach_type` for cgroup skb egress. `check_global_subprog_return_code()` applies simpler scalar/non-pointer checks for global subprogram exits.

## Fastcall And Metadata Maintenance

`bpf_verifier_inlines_helper_call()` reports helpers that verifier/JIT may inline under a fastcall-like contract, currently x86-64 specific. `bpf_get_call_summary()` summarizes helper or kfunc calls: number of parameters, void return, and whether fastcall applies.

`mark_fastcall_pattern_for_call()` scans spill/fill pairs around helper/kfunc calls, marks pattern instructions in `insn_aux_data`, records removable spill count for calls that actually use fastcall, and records when a subprogram must keep its fastcall stack. `mark_fastcall_patterns()` finds the lowest stack spill offset per subprogram and scans calls. `adjust_btf_func()` rewrites `func_info[].insn_off` to match discovered subprogram starts, excluding hidden subprograms.

`bpf_clear_singular_ids()` counts scalar IDs in a verifier state and clears IDs that appear only once, reducing unnecessary state coupling before later state comparison/pruning. The chunk ends inside `reg_type_mismatch_ok()`, which begins defining types that may legitimately vary at the same instruction across paths.

## Dependencies

This chunk relies heavily on verifier helpers and data structures defined outside the range:

- register/state primitives: `cur_regs`, `reg_state`, `cur_func`, `mark_reg_unknown`, `mark_reg_known_zero`, `mark_reg_invalid`, `check_reg_arg`, `check_func_arg_reg_off`, `reg_bounds_sync`, `reg_bounds_sanity_check`, `copy_register_state`, `bpf_for_each_reg_in_vstate`;
- reference and state-stack primitives: `acquire_reference`, `release_reference_state`, `push_stack`, `push_async_cb`, `find_prev_entry`, `widen_imprecise_scalars`, `free_func_state`, `init_func_state`;
- memory/argument validators: `check_func_arg`, `check_helper_mem_access`, `check_mem_access`, `check_mem_reg`, `check_mem_size_reg`, `check_kfunc_mem_size_reg`, `process_dynptr_func`, `process_iter_arg`, `process_timer_helper`, `process_timer_kfunc`, `process_spin_lock`, `process_kptr_func`, `check_map_field_pointer`;
- BTF/kfunc infrastructure: `fetch_kfunc_meta`, `btf_kfunc_is_allowed`, `btf_type_skip_modifiers`, `btf_struct_ids_match`, `btf_resolve_size`, `btf_find_struct_meta`, `btf_param_match_suffix`, special `BTF_ID_LIST` generated IDs;
- program/map/JIT hooks: `env->ops`, map ops, `bpf_jit_supports_subprog_tailcalls`, `bpf_jit_supports_exceptions`, `bpf_jit_supports_percpu_insn`, `bpf_jit_inlines_helper_call`;
- later fixup consumers of `env->insn_aux_data` fields such as map pointers, const register values, ALU sanitation metadata, fastcall patterns, kptr struct metadata, object sizes, insert offsets, and non-sleepable flags.

## Risks And Edge Cases

- Many verifier safety guarantees depend on correct metadata side effects in `insn_aux_data`; stale or conflicting map/key/ALU/fastcall metadata can affect later fixups.
- Helper and kfunc return modeling must stay synchronized with helper prototypes, BTF annotations, kfunc flags, and map field layouts. A mismatch can either reject valid programs or permit unsound pointer/reference states.
- Reference handling is fragile around nullable acquire returns, kptr exchange in RCU regions, dynptr clone/discard, graph insertion, struct_ops referenced kptr returns, `bpf_throw`, tail calls, and hidden LD_ABS exits.
- Lock and non-sleepable context counters are shared constraints across helpers, kfuncs, global calls, callbacks, RCU/preempt/IRQ APIs, and resource-spin-lock APIs. Missing a counter update can allow sleepable calls in unsafe regions or falsely report leaks.
- Packet pointer range proofs are intentionally narrow. Arithmetic or packet-changing helpers/kfuncs clear packet ranges and dynptr packet slices; failing to clear would be unsafe.
- Speculative-execution sanitation depends on consistent pointer limits across paths. The code rejects path conflicts and unsupported pointer bases because later fixup cannot safely mask them.
- Scalar range precision depends on range invariant maintenance after arithmetic and branch refinement. The code deliberately marks unknown when operators or operands are unsafe to model.
- Fastcall pattern removal is only safe if all stack accesses to fastcall spill slots are recognized pattern members; this chunk only marks candidates, while contract enforcement and removal occur later.

## Unresolved Cross-Chunk References

- The chunk begins in the middle of `check_func_arg()`, so full helper argument semantics for all `enum bpf_arg_type` cases require the previous chunk.
- `process_bpf_exit_full()` is only forward-declared and called for `bpf_throw`; its implementation and whole exit path are outside this chunk.
- `reg_type_mismatch_ok()` is truncated at the end of the line range, so the complete policy for type mismatch at the same instruction is in the next chunk.
- Consumers of ALU sanitation metadata, fastcall markings, map/key stores, object allocation metadata, and BTF function offset adjustments are outside this range, likely in later verifier fixup/JIT-prep code.
- Several callback and subprogram invariants depend on earlier subprogram discovery, liveness, BTF preparation, and call graph analysis not included in this chunk.
- Kfunc special ID availability depends on build config macros and generated BTF ID tables; behavior for unavailable IDs needs whole-file/build-context review.
