# Research: sources/bpf-next/include/linux/bpf.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf.h`
- Purpose: the central internal BPF kernel header. It defines core BPF program/map/link/trampoline/storage/iterator/offload/memory abstractions plus a large amount of inline execution and capability logic.
- Important symbols/configuration:
  - Core object model: `struct bpf_map_ops`, `bpf_map`, `bpf_prog`, `bpf_prog_aux`, `bpf_link`, `bpf_link_ops`, `bpf_prog_array`, `bpf_trampoline`, `bpf_dispatcher`, `bpf_struct_ops`, `bpf_token`.
  - Type systems: `enum bpf_type_flag`, `bpf_arg_type`, `bpf_return_type`, `bpf_reg_type`, `bpf_cgroup_storage_type`, `bpf_dynptr_type`, `btf_field_type`.
  - BTF-backed map value handling: `btf_record`, `bpf_obj_init*`, `bpf_obj_memcpy`, `bpf_obj_memzero`, `copy_map_value*`, `zero_map_value`.
  - Program execution contexts: `bpf_run_ctx`, `bpf_trace_run_ctx`, `bpf_tramp_run_ctx`, plus `bpf_set_run_ctx()` / `bpf_reset_run_ctx()`.
  - Fast-path program-array runners: `bpf_prog_run_array()`, `_uprobe()`, `_sleepable()`.
  - JIT/trampoline/dispatcher APIs are heavily feature-gated by `CONFIG_BPF_JIT`, `CONFIG_HAVE_STATIC_CALL`, `CONFIG_DYNAMIC_FTRACE_WITH_JMP`.
  - Many syscall-facing helpers and stubs are gated by `CONFIG_BPF_SYSCALL`; networking/offload pieces are further gated by `CONFIG_NET`, `CONFIG_INET`, `CONFIG_KEYS`, etc.
- Dependencies: this header fans into much of the kernel: crypto, files, memory control, BTF, RCU, static calls, modules, networking, perf, tracing, ftrace, workqueues, capabilities, and arch-specific text-poking/JIT support.
- Integration role:
  - Defines the stable internal contracts every BPF subsystem implementation uses: verifier hooks, map ops, program ops, helper prototypes, attach/link plumbing, storage/offload interfaces, and common execution helpers.
  - Acts as the hub joining BPF syscall, verifier, JIT, tracing, networking, local storage, cgroup, and struct_ops subsystems.
- Risks:
  - Heavy `#ifdef` branching means behavior and available APIs differ dramatically by build config.
  - Many inline helpers rely on strict lifetime/RCU/preemption rules (`migrate_disable`, `rcu_read_lock*`, recursion tracking, sleepable vs non-sleepable separation).
  - Structs like `bpf_map`, `bpf_prog_aux`, and `bpf_prog` are large, shared, and concurrency-sensitive; field semantics are easy to misuse.
  - Macro-generated declarations via `bpf_types.h` couple this header to enum ordering and config-dependent type registration.
- Study notes:
  - Start with `bpf_map`, `bpf_prog`, `bpf_link`, `bpf_prog_array`, and `bpf_func_proto`.
  - Then trace the three main planes: verification (`bpf_verifier_ops`), execution (`bpf_prog_run_array*`/dispatchers/trampolines), and object lifecycle (`*_get/put/new_fd`, link/token helpers).
  - Treat most function declarations here as subsystem boundaries; implementation is intentionally elsewhere.
