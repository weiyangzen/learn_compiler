# Research: sources/bpf-next/include/net/tcx.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/tcx.h`

- Purpose: TCX support layer for attaching BPF multi-program bundles to netdevice ingress/egress and coordinating mini-qdisc state.
- Important symbols/configuration: `struct tcx_entry` owns `miniq`, `bpf_mprog_bundle`, `miniq_active`, RCU head; `struct tcx_link` wraps `bpf_link`; most functionality exists only under `CONFIG_NET_XGRESS`, syscall-facing attach/query only under `CONFIG_BPF_SYSCALL`.
- Dependencies: `linux/bpf_mprog.h`, `net_device` `tcx_ingress/tcx_egress` pointers, RTNL, RCU, queue accounting helpers `net_inc_ingress_queue()` / `net_inc_egress_queue()`.
- Integration role: provides fetch/create/update/free helpers for device TCX attachment points, action-code normalization (`tcx_action_code()`), and feature-disabled stubs returning `-EINVAL`.
- Risks/study notes: nearly every mutating helper requires RTNL; lifetime is RCU-managed and `tcx_entry_sync()` explicitly waits for swapped program entries to quiesce; config-off stubs can mask missing feature support unless callers check for `-EINVAL`.
