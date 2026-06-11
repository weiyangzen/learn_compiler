# Research: sources/bpf-next/kernel/bpf/helpers.c

Source group: `group-003903-8ea123d44cad`
Grouped report: `Docs/researches/groups/group-003903-8ea123d44cad_research.md`

## `sources/bpf-next/kernel/bpf/helpers.c`

Purpose: central implementation of generic BPF helpers and kfuncs exposed across program types. This file is the kernel-side ABI layer between verifier-approved helper IDs / BTF kfunc registrations and concrete kernel behavior for maps, timers/workqueues, dynptrs, object lifetime, string ops, task/cgroup/key references, task_work, and iterator helpers.

Important symbols/configuration:
- `bpf_*_proto` tables define verifier-visible helper signatures: return kinds, arg kinds, sleepability, GPL gating, BTF IDs, and special memory qualifiers.
- `bpf_base_func_proto()` is the main dispatch gate from `enum bpf_func_id` to helper prototype, with capability filtering via `bpf_token_capable(..., CAP_BPF/CAP_PERFMON)` and lockdown checks for kernel reads.
- Async infra is built around `struct bpf_async_cb`, `struct bpf_hrtimer`, `struct bpf_work`, `struct bpf_async_kern`; operations are serialized with refcounts, `irq_work`, `call_rcu_tasks_trace()`, and per-cpu recursion guards.
- Dynptr support is implemented by `struct bpf_dynptr_kern` helpers such as `bpf_dynptr_from_mem`, `bpf_dynptr_read/write/data`, `bpf_dynptr_slice[_rdwr]`, `bpf_dynptr_adjust`, plus file-backed dynptr state in `struct bpf_dynptr_file_impl`.
- BTF kfunc registration happens through `BTF_KFUNCS_START/END(...)`, `generic_kfunc_set`, `common_kfunc_set`, and `kfunc_init()`.

Dependencies:
- Heavy coupling to verifier metadata and BTF: `linux/bpf_verifier.h`, `linux/btf.h`, `linux/btf_ids.h`, `struct btf_struct_meta`, `btf_record_has_field()`, verifier arg kinds like `ARG_PTR_TO_DYNPTR`.
- Relies on many kernel subsystems: cgroups, task/workqueues, hrtimers, RCU, slab allocators, keyrings, pid namespaces, perf/trace printing, file readers, and architecture-specific stack walking.
- Calls into other BPF subsystems for ringbuf helpers, skb/xdp dynptr IO, storage helpers, iteration, and tracing-only helpers declared `__weak`.

Integration role:
- Defines the shared helper/kfunc surface most BPF program types consume.
- Encodes verifier contracts directly in prototype metadata and in runtime invariants such as RCU-held checks for map access and zeroing on failed user-memory copies.
- Provides teardown hooks for map-embedded internal objects via `bpf_map_free_internal_structs()`.

Risks:
- Concurrency is subtle throughout async timer/work/task_work paths; many operations depend on exact refcount and grace-period ordering to avoid UAF or deadlock.
- Dynptr helpers vary by backing type; writable access is intentionally denied or indirect for readonly/file/nonlinear packet cases.
- String-format helper path (`bpf_bprintf_prepare`) is complex and security-sensitive because it sanitizes unsafe pointers and limits supported format specifiers.
- Capability gating in `bpf_base_func_proto()` is security critical; mistakes here widen helper exposure across program types.

Study notes:
- Read in slices: map helpers/protos, spinlocks, string conversion, bprintf path, async timer/workqueue, dynptrs, object/list/rbtree kfuncs, then task/cgroup/key/task_work helpers.
- Track the distinction between classic helper prototypes (`struct bpf_func_proto`) and BTF kfunc registrations; both are externally callable surfaces but governed differently.
- For async objects, follow reference ownership transitions in `__bpf_async_init()`, `bpf_async_schedule_op()`, `bpf_async_refcount_put()`, and `bpf_async_cancel_and_free()`.
