## `sources/bpf-next/kernel/bpf/verifier.c`

Partial view of the BPF verifier’s late front-end validation, attach-target validation, kfunc fixup, and top-level `bpf_check()` pipeline. This chunk is verifier core code: it validates instruction encodings, resolves pseudo immediates into kernel/map/BTF pointers, records resource references, verifies attach targets, runs control/data-flow passes, performs final instruction rewrites, and transfers verified resource ownership into `bpf_prog_aux`.

Important symbols and flow:

- `check_pseudo_btf_id()` / `__check_pseudo_btf_id()` resolve `BPF_PSEUDO_BTF_ID` `ldimm64` references to kernel symbol addresses via BTF and kallsyms. They classify resolved objects as `PTR_TO_MEM`, `PTR_TO_BTF_ID`, `MEM_PERCPU`, or read-only memory depending on BTF kind and datasec membership.
- `check_map_prog_compatibility()` centralizes map/program compatibility checks: exclusive program hash, spinlock/list/rbtree restrictions for tracing/socket filters, offload device matching, sleepable-program map allowlist, cgroup storage uniqueness, and arena restrictions.
- `__add_used_map()`, `add_used_map()`, `__add_used_btf()`, and `process_fd_array()` maintain verifier-owned references to maps/BTFs used by the program.
- `check_alu_fields()`, `check_jmp_fields()`, and `check_insn_fields()` enforce reserved-field rules for BPF instruction encodings before deeper verification.
- `check_and_resolve_insns()` is a major normalization pass. It validates registers/opcodes, rewrites map FDs/map indices/map-value pseudo loads into kernel addresses, resolves BTF IDs, records aux metadata, and rejects malformed `ldimm64` pairs.
- `sanitize_dead_code()` replaces verifier-unseen instructions with `ja -1` traps for unprivileged programs; privileged programs instead go through dead-code optimization passes.
- `do_check_common()`, `do_check_main()`, and `do_check_subprogs()` initialize verifier state and run `do_check()` for the main program and reachable global subprograms. They also prepare BTF-based function arguments and special-case exception callbacks.
- `check_struct_ops_btf_id()` validates struct_ops attachment: GPL license, attach BTF/module lifetime, supported member, private-stack support, refcounted argument restrictions, and ctx argument metadata.
- `bpf_check_attach_target()` validates tracing/ext/LSM attach targets against BTF, target BPF programs, syscall/security/error-injection constraints, sleepability, modify-return eligibility, and trampoline metadata.
- `check_attach_btf_id()` wraps attach validation for syscall, struct_ops, tracing, LSM, and extension programs, then creates/records a trampoline where needed.
- `specialize_kfunc()` and `bpf_fixup_kfunc_call()` rewrite or inline selected kfunc calls based on program context, attach type, sleepability, device binding, collection metadata, object allocation/drop metadata, and fsession helpers.
- `bpf_check()` is the top-level verifier entry point in this chunk. It allocates `bpf_verifier_env`, initializes logging and aux data, processes fd arrays, runs BTF/subprog/CFG/liveness/SCC/register-analysis passes, verifies main and global subprograms, applies fixups/optimizations, records used maps/BTFs, selects runtime/JIT, and releases resources on error.

Visible dependencies and configuration gates:

- Heavy reliance on BTF APIs: `btf_type_by_id`, `btf_type_is_func`, `btf_type_is_var`, `btf_distill_func_proto`, `btf_resolve_size`, `btf_try_get_module`, `btf_kfunc_is_modify_return`.
- Kernel symbol and module resolution through `kallsyms_lookup_name`, `find_kallsyms_symbol_value`, `module_put`, and BTF module references.
- BPF map/program infrastructure: `bpf_map`, `bpf_prog`, `bpf_prog_aux`, map ops, offload helpers, cgroup storage, arena maps, insn arrays, trampolines, and verifier ops.
- Conditional behavior under `CONFIG_FUNCTION_ERROR_INJECTION`, architecture-specific syscall prefixes, SMP/preemption/RCU config, KUnit/modules/x86 config, and BTF availability via `CONFIG_DEBUG_INFO_BTF`.
- JIT capabilities gate several features: arena maps, extension programs, private stack, fsession, far kfunc calls, and zext handling.

Integration role:

This chunk sits at the boundary between user-provided BPF bytecode and executable kernel/JIT program state. It converts external references such as FDs, fd-array indices, BTF IDs, attach BTF IDs, and kfunc IDs into internal verifier/runtime metadata. It also owns important lifetime transitions: temporary verifier references become `prog->aux->used_maps` / `used_btfs` on success, while failed verification releases maps, BTFs, modules, insn arrays, state tables, and logs.

Risks and sharp edges:

- Resource lifetime is delicate. Many paths acquire map, BTF, module, trampoline, and aux references; error exits must preserve original verifier errors while still releasing partially initialized state.
- Pseudo instruction rewriting is security-sensitive. Incorrect validation of `ldimm64` pairs, reserved fields, map value offsets, or BTF symbol resolution could expose kernel pointers or accept malformed bytecode.
- Sleepability checks are spread across map compatibility, attach-target checks, kfunc specialization, and program-type checks. Missing one can allow blocking behavior in non-sleepable contexts or reject valid programs.
- Attach validation has many special cases: BPF-to-BPF attach, extension replacement, fentry/fexit/fsession, raw tracepoints, LSM, syscall names, error injection, denylisted functions, and noreturn functions.
- `bpf_check()` ordering matters. Several later passes assume earlier normalization, BTF checks, CFG/postorder/liveness/SCC computation, and attach metadata have already succeeded.

Study notes:

- Read `bpf_check()` first as the pass ordering map, then inspect each called helper in order.
- Track ownership separately from validation: `used_maps`, `used_btfs`, `attach_btf_mod`, `dst_trampoline`, and `insn_aux_data` each have different success/error lifetimes.
- Pay special attention to `insn_aux_data`; this chunk uses it to carry map indexes, BTF variable metadata, original indexes, kfunc metadata, dead-code visibility, and later rewrite hints.
- The verifier distinguishes acceptance-time normalization from final runtime rewriting: pseudo loads are resolved early, but `convert_pseudo_ld_imm64()` only clears pseudo source registers after success.
- Attach and kfunc logic are tightly coupled to BTF IDs, so malformed or missing BTF is often handled as verifier rejection rather than fallback behavior.
