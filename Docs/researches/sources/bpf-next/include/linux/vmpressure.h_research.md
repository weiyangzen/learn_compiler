# Research: sources/bpf-next/include/linux/vmpressure.h

Source group: `group-003823-d232530a05ff`
Grouped report: `Docs/researches/groups/group-003823-d232530a05ff_research.md`

## `sources/bpf-next/include/linux/vmpressure.h`
Provides the memcg-backed vmpressure API and the `struct vmpressure` state used to aggregate scanned/reclaimed ratios and eventfd listeners. Important fields are the scanned/reclaimed counters protected by `sr_lock`, the registered event list protected by `events_lock`, and the async `work_struct`; under `CONFIG_MEMCG` real APIs exist, otherwise calls compile to no-ops. Integration is with reclaim and cgroup memory pressure notifications; study the dual-lock design and config stubbing, since callers must tolerate the feature disappearing entirely in non-memcg builds.
