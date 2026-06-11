# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/ckmmu.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/ckmmu.h`
- Purpose: ABI v2 MMU/TLB register access and page-directory setup.
- Key symbols: `read/write_mmu_*`, `tlb_invalid_all/local_tlb_invalid_all`, `setup_pgd()`, `NOP32`.
- Dependencies/integration: uses `mfcr/mtcr`, `sync_is`, optional `CONFIG_CPU_HAS_TLBI`.
- Risks: `setup_pgd()` includes a hardcoded 64-instruction nop train after register writes, implying hardware timing/hazard constraints.
- Study notes: v2 adds stronger barriers and optional dedicated TLB invalidation instructions.
