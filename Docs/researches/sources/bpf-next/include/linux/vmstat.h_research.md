# Research: sources/bpf-next/include/linux/vmstat.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vmstat.h`
Central memory-statistics API: per-CPU VM event counters, global/node/zone atomic stats, NUMA event helpers, and folio-aware wrappers. Important pieces are `struct vm_event_state`, the `count_vm_event*()` inlines gated by `CONFIG_VM_EVENT_COUNTERS`, SMP vs non-SMP implementations of page-state modification, and name lookup helpers indexing into `vmstat_text[]`. Dependencies include `mmzone.h`, `vm_event_item.h`, per-CPU primitives, and static keys; risks/study notes are racy-but-intentional counter semantics, byte-vs-page accounting for some node stats, and config-dependent behavior changes for NUMA, SMP, memcg, and debug features.
