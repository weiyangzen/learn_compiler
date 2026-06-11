# Research: sources/bpf-next/arch/sparc/include/asm/io-unit.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/io-unit.h`
- Purpose: describes the sun4d IO-UNIT DVMA translation hardware and kernel bookkeeping for its page table/bitmap allocator.
- Key symbols/config: fixed DMA window constants (`IOUNIT_DMA_BASE/SIZE`, `IOUNIT_DVMA_SIZE`), IOPTE bit definitions (`IOUPTE_*`), `struct iounit_struct`, and bitmap partition constants `IOUNIT_BMAP*`.
- Dependencies/integration: pulls in `spinlock`, page-table, and page definitions; used by sun4d DVMA allocation and SBUS DMA translation code.
- Risks/study notes: the DMA aperture is fixed at 64MB with the last 1MB reserved, so fragmentation/allocator policy matters; comments note unknown streaming-cache programming details.
