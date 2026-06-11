# Research: sources/bpf-next/kernel/bpf/cgroup.c

Source group: `group-003901-5f14c9575b43`
Grouped report: `Docs/researches/groups/group-003901-5f14c9575b43_research.md`

## `sources/bpf-next/kernel/bpf/cgroup.c`
- Purpose: core attachment, inheritance, execution, and teardown logic for cgroup-attached BPF programs, including classic cgroup hooks, cgroup-local storage, BPF link support, and verifier/proto support for cgroup-specific program types.
- Important symbols: `bpf_prog_run_array_cg()` is the central execution wrapper, iterating the effective program array under RCU and exposing `struct bpf_cg_run_ctx`; attachment lifecycle is handled by `__cgroup_bpf_attach()`, `__cgroup_bpf_detach()`, `__cgroup_bpf_replace()`, `compute_effective_progs()`, and `update_effective_progs()`.
- Configuration/dependencies: heavy use of `CONFIG_BPF_LSM`, `CONFIG_NET`, and `CONFIG_INET`; depends on cgroup core locking/notifiers, `bpf_prog_array`, trampoline linking for `BPF_LSM_CGROUP`, socket/sysctl helpers, sk storage, and cgroup storage maps. Static keys `cgroup_bpf_enabled_key[]` are toggled per attach type.
- Integration role: maintains per-cgroup attached program lists plus inherited/effective arrays across descendants, exposes syscall-facing attach/detach/query/link entrypoints, and implements execution entrypoints for skb, sock, sock_addr, sock_ops, device permission, sysctl, and sockopt hooks.
- ABI/tooling relevant pieces: verifier ops for cgroup device/sysctl/sockopt contexts define allowed field access and BPF IR rewrites (`convert_ctx_access`); helper prototypes such as `bpf_get_local_storage`, `bpf_get_retval`, `bpf_set_retval`, and sysctl/sockopt helpers gate helper availability by attach type.
- Risks/study notes: attachment semantics are subtle around `BPF_F_ALLOW_MULTI`, `BPF_F_ALLOW_OVERRIDE`, `BPF_F_REPLACE`, `BPF_F_BEFORE/AFTER`, and revision checks; teardown is highly async and refcounted (`percpu_ref`, workqueue); failure recovery on effective-array recomputation can fall back to in-place purge logic; link auto-detach and LSM trampoline cleanup must stay paired.
