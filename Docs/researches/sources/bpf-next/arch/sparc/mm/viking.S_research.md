# Research: sources/bpf-next/arch/sparc/mm/viking.S

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/mm/viking.S`
Purpose: cache and TLB primitives for Viking/MXCC, including sun4d SMP-serialized TLB flush variants. Important symbols: `viking_flush_page`, `viking_mxcc_flush_page`, `viking_flush_cache_*`, `viking_flush_tlb_*`, and `sun4dsmp_flush_tlb_*` guarded by `CONFIG_SMP`. Dependencies/integration: selected from `srmmu.c` based on Viking/MXCC detection; depends on MM offsets, SRMMU context register access, and MXCC definitions. Risks/study notes: cache flushing is partly coarse and partly tag-scan based; sun4d SMP path uses a global byte spinlock to serialize broadcast flushes around a known hardware FIFO bug.
