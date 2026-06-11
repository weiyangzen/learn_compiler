## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

This chunk is the tail of a large kernel-facing header. Its purpose here is to expose BTF-compatible type aliases and BPF-visible kernel symbol prototypes so libbpf/BPF programs can compile against LoongArch kernel layouts and callable kfuncs without including in-kernel headers directly.

Important symbols and configuration visible in this chunk:
- Large families of `typedef` function-pointer aliases such as `btf_trace_xfs_*`, `btf_trace_xhci_*`, `btf_trace_xlog_*`, `btf_trace_xprt_*`. These encode trace/BTF callback signatures for filesystem, USB/xHCI, logging, and RPC subsystems.
- Generic callback typedefs like `device_iter_t`, `parse_pred_fn`, `pcm_transfer_f`, `rpc_action`, `task_work_func_t`, `xfs_btree_query_range_fn`, `xprt_switch_find_xprt_t`. These mirror kernel callback ABI shapes used by tracing or verifier-aware BPF interactions.
- Forward declarations for opaque kernel structs near the end, such as `struct bpf_iter`, `struct creds`, `struct landlock_ruleset_attr`; these reduce dependency fan-out while still allowing pointer-typed references.
- `#ifndef BPF_NO_KFUNC_PROTOTYPES` gates the exported BPF kfunc declarations.
- `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX` with `#pragma clang attribute pop` closes a preserve-access-index region, which matters for CO-RE field access stability.
- `#endif /* __VMLINUX_H__ */` confirms this is the file terminus.

Dependencies and integration role:
- Depends on many kernel types already defined earlier in the same header: `struct cgroup`, `struct bpf_dynptr`, `struct task_struct`, `struct xdp_md`, `struct sock`, `struct xfs_*`, `struct xhci_*`, and many scalar typedefs.
- The `extern ... __weak __ksym;` declarations form the BPF kfunc import surface. Visible groups include:
  - memory/object management: `bpf_arena_*`, `bpf_obj_*`, `bpf_percpu_obj_*`
  - cgroup/task refs: `bpf_cgroup_*`, `bpf_task_*`, `bpf_task_under_cgroup`
  - CPU masks: `bpf_cpumask_*`
  - crypto and signature helpers: `bpf_crypto_*`, `bpf_verify_pkcs7_signature`
  - dynptr and iterator APIs: `bpf_dynptr_*`, `bpf_iter_*`
  - intrusive containers and ref mgmt: `bpf_list_*`, `bpf_rbtree_*`, `bpf_refcount_acquire_impl`
  - execution/context helpers: `bpf_cast_to_kern_ctx`, `bpf_rdonly_cast`, `bpf_throw`, `bpf_session_*`
  - networking/XDP helpers: `bpf_sk_assign_tcp_reqsk`, `bpf_sock_destroy`, `bpf_xdp_*`
  - scheduler/IRQ/RCU helpers: `bpf_local_irq_*`, `bpf_preempt_*`, `bpf_rcu_read_*`
  - exported TCP congestion-control helpers: `cubictcp_*`, `tcp_*`
- In practice this header is an ABI bridge: BPF programs include it so verifier-checked programs can name kernel structs, callback signatures, and kfuncs consistently.

Risks:
- This surface is tightly coupled to a specific kernel/BTF snapshot and architecture path (`loongarch`); mismatches can break CO-RE assumptions or kfunc availability.
- `__weak __ksym` declarations imply optional symbol presence; code using them must tolerate kernel-version differences.
- The callback typedef volume is high and signatures are exacting; small type mismatches would fail verifier checks or compilation.
- Because this is only the final chunk, actual struct layouts and macro context for many referenced types are outside the visible excerpt.

Study notes:
- Read this as an exported kernel ABI catalog, not handwritten business logic.
- The most useful anchors are the kfunc families and the preprocessor guards, since they show what BPF programs are allowed to call and under which compile-time modes.
- When researching users of this header, look for direct calls to the visible kfunc names and for typed hook declarations using the `btf_trace_*` aliases.
