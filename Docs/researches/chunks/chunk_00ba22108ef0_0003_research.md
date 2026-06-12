# Chunk Research: chunk_00ba22108ef0_0003

Source path: `sources/linux/kernel/bpf/verifier.c`
Line range: 17318-20203

## Scope

This chunk covers the verifier's late instruction-analysis path and top-level program verification orchestration. It starts inside pointer-type mismatch policy, then defines the main per-instruction verifier loop, pseudo `ldimm64` resolution for maps/BTF, verifier state cleanup, subprogram verification, attach-target validation, kfunc call fixups, and `bpf_check()`, the public verifier entry point for BPF program loading.

## APIs and Entry Points

- `save_aux_ptr_type(env, type, allow_trust_mismatch)` stores per-instruction pointer source type in `env->insn_aux_data[env->insn_idx].ptr_type` and rejects paths that reuse one instruction with incompatible pointer classes. When `allow_trust_mismatch` is true, it can merge `PTR_TO_MEM`/`PTR_TO_BTF_ID` trustedness and read-only flags to force safer probe-memory handling.
- `process_bpf_exit_full(env, do_print_state, exception_exit)` centralizes BPF exit processing, resource leak checks, nested function exit unwinding, and return-code validation. It returns local control codes `PROCESS_BPF_EXIT` or `INSN_IDX_UPDATED` for `do_check()`.
- `check_indirect_jump(env, insn)` validates `gotox *dst_reg` using a `PTR_TO_INSN` register backed by `BPF_MAP_TYPE_INSN_ARRAY`, expands possible target offsets from the map, pushes all but one target onto verifier stack, and transfers `env->insn_idx` to the final target.
- `do_check_insn(env, do_print_state)` dispatches one instruction by class to ALU, memory, jump/call/exit, atomic, `ld_abs`, and `ld_imm` handlers. It is the immediate instruction semantics layer used by the loop in `do_check()`.
- `do_check(env)` is the main abstract-interpretation loop. It enforces complexity limits, state pruning, jump history, offload validation, verifier logging, speculative nospec handling, branch-pop scheduling, and instruction index advancement.
- `check_and_resolve_insns(env)` performs early opcode/field validation and rewrites pseudo `BPF_LD | BPF_IMM | BPF_DW` instructions into concrete map or kernel-symbol addresses while filling instruction auxiliary metadata.
- `do_check_common(env, subprog)`, `do_check_main(env)`, and `do_check_subprogs(env)` allocate initial verifier state, seed argument register types, run `do_check()`, and lazily verify called global subprograms.
- `bpf_check_attach_target(log, prog, tgt_prog, btf_id, tgt_info)` validates tracing/extension/LSM attach targets, resolves BTF function prototypes and target addresses, and enforces sleepability, fentry/fexit nesting, extension compatibility, and modify-return policy.
- `check_attach_btf_id(env)` wraps attach-target validation for program type, sets verifier ops for freplace, stores attach metadata in `prog->aux`, rejects denied/noreturn targets, and creates a trampoline.
- `bpf_fixup_kfunc_call(env, insn, insn_buf, insn_idx, cnt)` converts verified kfunc calls into executable call sequences or inlined instruction sequences using kfunc descriptors and instruction auxiliary metadata.
- `bpf_check(prog, attr, uattr, uattr_size)` is the visible verifier entry point for loading a BPF program. It allocates `bpf_verifier_env`, runs all prechecks, CFG/liveness/data-flow passes, semantic verification, post-verification rewrites, log finalization, used map/BTF transfer, runtime selection, and cleanup.

## Control Flow

`do_check()` loops until the verifier stack is empty. Each iteration validates `env->insn_idx`, increments `env->insn_processed`, snapshots `state->last_insn_idx`/`state->insn_idx`, handles prune points through `bpf_is_state_visited()`, records jump history, services signals/rescheduling, logs state/instruction text, and lets offload backends verify the current instruction. It marks the instruction seen before checking precomputed constant register assumptions and speculative `nospec` state.

After `do_check_insn()` returns, `do_check()` interprets the result as: negative error, `PROCESS_BPF_EXIT`, `INSN_IDX_UPDATED`, or normal fall-through. Recoverable speculative errors set `insn_aux->nospec`, clear ALU sanitization state, and terminate that speculative path. Branch/path termination goes through the `process_bpf_exit` label, where branch counts are updated and `pop_stack()` chooses the next pending verifier state or ends verification.

The instruction dispatcher maps BPF classes to specialized validators. Calls are restricted while locks are held except allowed unlock/kptr exchange/kfunc cases, then routed to subprogram, kfunc, or helper call checking. Direct jumps update `env->insn_idx`; indirect jumps validate an instruction-array map and fan out target paths. `BPF_EXIT` defers to `process_bpf_exit_full()`.

`check_and_resolve_insns()` first computes the program tag, then walks instruction memory linearly. Double-wide load-immediate instructions require a valid zeroed second half, reserved `off == 0`, and one of the known pseudo source encodings. Pseudo BTF IDs are resolved through `check_pseudo_btf_id()`. Pseudo map FD/index forms add the map to `env->used_maps`, store `aux->map_index`, and rewrite immediates to either the map pointer or a direct value pointer. Other instructions go through opcode-table and reserved-field validation.

`bpf_check()` sequences verifier phases roughly as allocation and capability setup, fd-array ingestion, BTF/subprogram/kfunc discovery, instruction resolution, offload preparation, CFG/postorder/liveness/attach checks, constant-register and dead-branch analysis, SCC/live-register/fastcall analysis, main and global subprogram semantic checks, optional offload finalization, stack-depth and rewrite passes, context/fixup/subregister/call-arg rewrites, log finalization, successful used-map/BTF publication, pseudo immediate conversion, runtime selection, and cleanup.

## State and Data Mutations

- `env->insn_aux_data` is central. This chunk writes `ptr_type`, `btf_var`, `map_index`, `map_off`, `seen`, `zext_dst`, `orig_idx`, speculative `nospec`/`alu_state`, and kfunc fixup fields such as `kptr_struct_meta`, `obj_new_size`, `insert_off`, `arg_prog`, and `non_sleepable`.
- `env->cur_state`, verifier stack, `free_list`, `explored_states`, SCC info, and branch counters are allocated, pruned, popped, and released by `do_check_common()`, `do_check()`, and `free_states()`.
- Map and BTF lifetime state is accumulated in `env->used_maps`, `env->used_map_cnt`, `env->used_btfs`, and `env->used_btf_cnt`. Successful verification copies these arrays into `prog->aux->used_maps` and `prog->aux->used_btfs`; failure paths release refs locally.
- Program auxiliary state is updated for stack depth, struct_ops attach info, attach target metadata, saved destination program type/attach type, destination trampoline, arena map, verifier zext behavior, verified instruction count, and temporary extension-program attach type inheritance.
- Global/static state touched here includes lazy `btf_vmlinux` initialization under `bpf_verifier_lock`, denied BTF ID sets, noreturn deny set, and module references for BTF/attach targets.
- Instruction memory is mutated: pseudo map/BTF `ldimm64` immediates become kernel pointers or symbol addresses; dead code in unprivileged verification becomes `ja -1`; later fixup phases may inline or replace kfunc calls; successful programs have pseudo `ldimm64` source registers normalized by `convert_pseudo_ld_imm64()`.

## Dependencies

This chunk depends heavily on earlier verifier helpers for register and memory semantics: `check_alu_op()`, `check_load_mem()`, `check_store_reg()`, `check_atomic()`, `check_mem_access()`, `check_cond_jmp_op()`, `check_ld_abs()`, `check_ld_imm()`, helper/kfunc/subprogram call checkers, verifier state comparison/pruning, and reference/resource leak checks.

It relies on BTF and kernel symbol infrastructure: `btf_type_by_id()`, `btf_name_by_offset()`, `btf_resolve_size()`, `btf_type_skip_modifiers()`, `btf_distill_func_proto()`, `kallsyms_lookup_name()`, raw tracepoint lookup, module BTF refcounting, BTF ID sets, LSM hooks, struct_ops descriptors, and kfunc descriptors.

Map handling depends on fd lookup helpers, map refcounting, map direct-value address callbacks, cgroup storage assignment, offload device matching, arena support, instruction-array initialization/copy/release, and map-specific record metadata for locks/list/rbtree fields.

Top-level verification depends on passes defined outside this chunk: BTF info validation, subprogram/kfunc discovery, CFG checking, postorder computation, stack liveness, constant register computation, dead branch pruning, topological sorting, SCC computation, live register analysis, fastcall pattern marking/removal, loop optimization, dead-code optimization, context access conversion, misc fixups, subregister zero-extension optimization, and runtime selection.

## Risks and Invariants

- Pointer type reuse is security-sensitive. `save_aux_ptr_type()` rejects intersecting paths using incompatible pointer classes at one instruction; loosening `reg_type_mismatch_ok()` or trust merging could allow one branch's proof to be reused for unsafe memory access in another branch.
- `check_indirect_jump()` assumes `PTR_TO_INSN` registers are correctly tied to initialized `BPF_MAP_TYPE_INSN_ARRAY` maps. Index range overflow and `map->max_entries` checks prevent out-of-table jumps; failure to maintain unique target collection or marking would affect path coverage.
- The `do_check()` loop must keep `prev_insn_idx`, `env->insn_idx`, branch counts, and verifier stack synchronized. Incorrect handling of `PROCESS_BPF_EXIT`, `INSN_IDX_UPDATED`, speculative `nospec`, or `pop_stack()` can either skip reachable code or loop verification indefinitely.
- Pseudo instruction resolution rewrites user-provided FDs/BTF IDs into kernel addresses before deeper verification. It must validate double-wide instruction shape, reserved fields, fd-array bounds, BTF object ownership, and direct map value offsets to avoid stale pointers or confused metadata.
- Refcount transfer is split between verifier-local arrays and program auxiliary arrays. Error paths depend on whether `prog->aux->used_maps`/`used_btfs` have been set; partial allocation failures after map/BTF copying are a subtle leak/double-free boundary.
- Attach validation has many compatibility gates: extension programs cannot replace unreliable/static or non-JITed targets, cannot create extension recursion, and cannot extend fentry/fexit/fsession. Sleepable and modify-return permissions depend on config, BTF/kfunc flags, LSM hooks, syscall naming, error-injection lists, and module symbol resolution.
- `bpf_check()` frees `env->explored_states` at `skip_full_check` before later cleanup uses `free_states()` only inside `do_check_common()`. Passes before semantic verification must not leave live state requiring `free_states()` cleanup.
- Privileged and unprivileged post-verification rewrites differ: privileged programs may hard-wire/remove dead code and NOPs, while unprivileged programs sanitize unseen code into a trapping jump. This is a security boundary around dead-at-runtime code.

## Unresolved Cross-Chunk References

- The start of `reg_type_mismatch_ok()` is outside this chunk, so the complete set of pointer classes allowed to vary across paths is only partially visible.
- `process_bpf_throw` or other exceptional-exit callers are not visible; `process_bpf_exit_full(..., exception_exit=true)` behavior is present but its call sites are outside this range.
- Core verifier semantics for ALU, memory, helper calls, kfunc calls, subprogram calls, branch checks, resource leaks, and state pruning are referenced but defined in earlier chunks.
- CFG, liveness, SCC, constant-register, dead-branch, fastcall, loop optimization, context conversion, and misc fixup implementations are external to this chunk, even though `bpf_check()` orders them.
- Kfunc descriptor population and special kfunc ID lists are outside this range; this chunk only specializes and rewrites calls after prior validation has stored descriptor and aux metadata.
- Attach-related helpers for LSM, struct_ops, trampolines, BTF type matching, module symbol lookup, and architecture/config-specific policies are referenced but not fully defined here.
- Final cleanup and release behavior for program auxiliary map/BTF arrays after runtime selection is outside this chunk; this chunk only covers verifier-side handoff and immediate failure cleanup.
