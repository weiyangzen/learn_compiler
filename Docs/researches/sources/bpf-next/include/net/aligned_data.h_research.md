# Research: sources/bpf-next/include/net/aligned_data.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/aligned_data.h`
- Purpose: defines globally shared network counters laid out to reduce SMP false sharing.
- Important symbols: `struct net_aligned_data` with `____cacheline_aligned_in_smp` fields; always `net_cookie`, and under `CONFIG_INET` also `tcp_memory_allocated` / `udp_memory_allocated`.
- Dependencies/integration: includes atomic types and exports a single instance `net_aligned_data`.
- Risks/study notes: this is performance-sensitive layout, not algorithmic logic. The config guard means IPv4/IPv6-enabled builds expose more counters; any size/layout assumptions must respect `CONFIG_INET`.
