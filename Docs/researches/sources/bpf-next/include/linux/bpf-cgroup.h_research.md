# Research: sources/bpf-next/include/linux/bpf-cgroup.h

Source group: `group-003746-6332b13ace32`
Grouped report: `Docs/researches/groups/group-003746-6332b13ace32_research.md`

## `sources/bpf-next/include/linux/bpf-cgroup.h`
- Purpose: operational interface for cgroup-attached BPF programs, including attach-type mapping, storage objects, execution wrappers, and attach/query APIs.
- Important symbols:
  - `to_cgroup_bpf_attach_type()` maps UAPI `enum bpf_attach_type` to internal cgroup attach types.
  - `cgroup_bpf_enabled_key[]` and `cgroup_bpf_enabled()` use jump labels for fast-path bypass.
  - Storage structs: `bpf_storage_buffer`, `bpf_cgroup_storage`, `bpf_cgroup_link`, `bpf_prog_list`.
  - Core execution hooks: `__cgroup_bpf_run_filter_*()` family for skb, socket, sock_addr, sock_ops, sysctl, sockopt, device checks.
  - Numerous `BPF_CGROUP_RUN_*` macros provide guard logic, locking, and return-value/flag plumbing.
  - Attachment/query entry points: `cgroup_bpf_prog_attach/detach/query`, `cgroup_bpf_link_attach`, helper proto lookup.
- Configuration/state:
  - Entire active API is gated by `CONFIG_CGROUP_BPF`; disabled builds get inline stubs/macros returning `0`, `retval`, or `-EINVAL`.
  - `CONFIG_BPF_LSM` also affects available attach types.
- Dependencies: `linux/bpf.h`, static keys, socket/cgroup/net headers, RCU program arrays, and BPF local storage types.
- Integration role: this is the execution and control-plane boundary between networking/sysctl/device code paths and cgroup-scoped BPF policy.
- Risks:
  - Macro wrappers hide locking and socket shape assumptions (`sk_fullsock`, `sk_to_full_sk`, `lock_sock`); misuse can change context/locking semantics.
  - Some attach points can return side-band flags in upper bits (`BPF_RET_BIND_NO_CAP_NET_BIND_SERVICE`).
  - Stubs on disabled configs can mask missing feature support if callers do not check for `-EINVAL`.
- Study notes: focus on which wrappers do opportunistic checks (`cgroup_bpf_enabled`, `cgroup_bpf_sock_enabled`) before invoking slower paths.
