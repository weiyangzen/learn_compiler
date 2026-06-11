# Research: sources/bpf-next/drivers/net/netkit.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netkit.c`
Defines `netkit`, a BPF-programmable virtual network device/link kind with single or paired modes, optional peer scrubbing, queue leasing for XSK, and attachable multi-program pipelines via `bpf_mprog`. Key areas are the fast-path `netkit_xmit()` plus `netkit_run()`, rtnl link creation/change/delete, BPF prog and BPF link attach/detach/query helpers, and notifier-based cleanup when leased physical queues disappear. Dependencies are deep kernel networking internals: rtnl link ops, BPF mprog/link infrastructure, XSK queue leasing APIs, TCX-compatible action semantics, and notifier/RCU synchronization. Risks/study notes: attach/detach flows rely on explicit RCU sync when swapping active entries; only primary devices can manage paired-link settings; queue leasing and unregister paths are subtle and guarded against double-queueing during teardown.
