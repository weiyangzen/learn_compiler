# Research: sources/bpf-next/arch/arm/include/asm/mcpm.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/mcpm.h`
Purpose: public ARM MCPM cluster/CPU power-management interface plus C/assembly-shared state layout. Key symbols/config: `MAX_CPUS_PER_CLUSTER`, `MAX_NR_CLUSTERS`, entry-vector/early-poke setters, power APIs (`mcpm_cpu_power_up/down/suspend`, `mcpm_wait_for_cpu_powerdown`), platform callback table `struct mcpm_platform_ops`, sync state structs and fixed byte offsets/macrostates (`CPU_*`, `CLUSTER_*`, `INBOUND_*`). Dependencies/integration: pulls `linux/types.h` and cache-line alignment from `cacheflush.h`; backend platform code registers ops, low-level assembly consumes the offset macros. Risks/study notes: ABI-like layout is fragile because assembly depends on exact field placement and `__CACHE_WRITEBACK_GRANULE`; comments describe important calling-context rules (IRQs disabled, sleepable context, last-man-standing cluster semantics).
