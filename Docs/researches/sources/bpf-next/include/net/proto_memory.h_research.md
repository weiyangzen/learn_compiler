# Research: sources/bpf-next/include/net/proto_memory.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/proto_memory.h`
- Purpose: helpers for per-protocol socket memory pressure detection and per-CPU memory-account batching.
- Important symbols: `SK_MEMORY_PCPU_RESERVE`, `sk_has_memory_pressure`, `proto_memory_pressure`, `sk_under_memory_pressure`, `proto_memory_allocated`, `proto_memory_pcpu_drain`, `sk_memory_allocated_add/sub`.
- Dependencies: socket core, memcg socket accounting, `net_hotdata`.
- Integration role: shared by transport protocols to maintain cheaper per-CPU socket memory accounting while still honoring global and memcg pressure.
- Risks/study notes: per-CPU counters flush only past configurable thresholds; `sk_bypass_prot_mem` bypasses protocol memory pressure but not memcg checks.
