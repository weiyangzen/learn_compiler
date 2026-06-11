# Research: sources/bpf-next/drivers/soc/qcom/smem.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/smem.c`
- Purpose: Qualcomm Shared Memory Manager implementing global/private SMEM heap discovery, allocation, lookup, free-space queries, virtual-to-physical translation, and socinfo helpers.
- Important symbols/configuration: core on-memory layouts are `smem_header`, `smem_ptable`, `smem_partition_header`, `smem_private_entry`, `smem_info`. Global singleton `__smem` starts at `-EPROBE_DEFER`. Version handling distinguishes legacy global heap (`SMEM_GLOBAL_HEAP_VERSION=11`) from partition-based global heap (`SMEM_GLOBAL_PART_VERSION=12`).
- Dependencies: hwspinlock, reserved-memory or `memory-region`, optional `qcom,rpm-msg-ram` extra region, ioremap of shared memory, socinfo registration, and consumers of exported SMEM APIs.
- Integration role: foundational shared-memory service for many Qualcomm drivers, including stats, SMP2P, and socinfo-related helpers.
- Risks: shared-memory structure parsing is security/robustness critical; many paths rely on firmware-populated metadata and use `WARN_ON` bounds checks. Global singleton design means remove/probe ordering matters for all consumers.
- Study notes: allocations are allocate-only and synchronized by a remote hwspinlock. Private partitions contain two growth directions: uncached entries grow upward from the header, cached entries grow downward from the end.
