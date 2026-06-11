# Research: sources/bpf-next/arch/arc/mm/ioremap.c

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/mm/ioremap.c`
Purpose: ARC `ioremap`/`iounmap` implementation with an optimization for hardware-uncached physical windows. Important symbols are `arc_uncached_addr_space`, `ioremap`, `ioremap_prot`, and `iounmap`; ARCompact uses `ARC_UNCACHED_ADDR_SPACE`, while ARCv2 uses runtime `perip_base/perip_end` discovered in cache init. Dependencies are generic ioremap helpers, page protections, and the cache-layer peripheral aperture globals. Integration role: maps device physical ranges into kernel virtual space while preserving uncached semantics. Risk/study note: bypassing MMU mapping by casting `paddr` to pointer is only done for the uncached aperture, so any mistake in aperture detection would create hard-to-debug aliasing or access-control issues.
