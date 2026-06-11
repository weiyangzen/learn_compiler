# Research: sources/bcc/src/cc/api/BPFTable.h

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/src/cc/api/BPFTable.h`
Template-heavy public declarations for typed BPF map access. `BPFTableBase` and `BPFQueueStackTableBase` centralize raw map syscalls; derived templates cover arrays, per-CPU arrays/hashes, map-in-map, storage maps, queue/stack, plus concrete wrappers for perf buffers/events and special tables. Dependencies are `TableDesc`, libbpf syscall wrappers, kernel `linux/bpf.h`, and `StatusTuple`. Study note: this is where type constraints are enforced at runtime (`desc.type` checks) and where per-CPU leaf alignment requirements are documented and validated.
