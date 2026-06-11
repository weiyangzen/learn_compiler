# Research: sources/bpf-next/arch/powerpc/platforms/powernv/memtrace.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/memtrace.c`
- Purpose: Runtime allocation of node-local physically contiguous RAM for tracing, removal from normal linear mapping, and exposure through debugfs for read/mmap access.
- Important symbols/config: `memtrace_entry`, `memtrace_enable_set/get`, `memtrace_alloc_node()`, `memtrace_free_regions()`, debugfs `enable` control, and `CONFIG_PPC_MEMTRACE` gating from Kconfig.
- Dependencies/integration: uses memory hotplug primitives (`arch_remove_linear_mapping`, `arch_create_linear_mapping`, `free_contig_range`), page offline bits, NUMA iteration, debugfs, and custom cache flushing before noncached remap.
- Risks/study notes: operations are intrusive and can strand memory if partial failures occur; the API relies on userspace writing an aligned size to debugfs. The lifetime model is important: allocation/offline/remap on enable, full rollback via `memtrace_free_regions()` on disable.
