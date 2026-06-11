# Research: sources/bcc/libbpf-tools/memleak.bpf.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/memleak.bpf.c`
- **Purpose:** Core eBPF logic for tracking outstanding allocations in either userspace allocators or kernel allocation tracepoints.
- **Important symbols/configuration:** Read-only tunables include `min_size`, `max_size`, `page_size`, `sample_rate`, `trace_all`, `stack_flags`, `wa_missing_free`, and `combined_only`. Maps include per-thread temporary state (`sizes`, `memptrs`), outstanding allocations by address (`allocs`), aggregate stats by stack (`combined_allocs`), and `stack_traces`. Helper flow centers on `gen_alloc_enter()`, `gen_alloc_exit2()`, and `gen_free_enter()`.
- **Dependencies/integration/risks:** Depends on `maps.bpf.h`, `memleak.h`, and kernel-version abstraction helpers from `core_fixes.bpf.h`. It integrates with many uprobes and tracepoints attached from user space. Risks include sampling bias via `ktime % sample_rate`, possible multiplication overflow in `calloc_enter`, ambiguity between page PFNs and virtual addresses in mixed kernel modes, and aggregation packing limits in `combined_alloc_info` (`40` bits size, `24` bits count).
