# Research: sources/bpf-next/arch/sparc/include/asm/iommu_64.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/iommu_64.h`
- Purpose: sparc64 IOMMU and ATU metadata definitions for legacy IOMMU and newer IOTSB/ATU-style DMA translation.
- Key symbols/config: 64-bit `IOPTE_*` bits, `struct iommu_arena`, `struct atu_iotsb`, `struct atu`, `struct iommu`, `struct strbuf`, and `iommu_table_init()`.
- Dependencies/integration: builds on `iommu-common.h`; feeds sparc64 DMA mapping, context allocation, and streaming-buffer management.
- Risks/study notes: there are two translation models here (`iommu.tbl` and `atu`); drivers must not assume a single flat IOMMU backend. `DECLARE_BITMAP(ctx_bitmap, IOMMU_NUM_CTXS)` shows the hardware context count is first-class state.
