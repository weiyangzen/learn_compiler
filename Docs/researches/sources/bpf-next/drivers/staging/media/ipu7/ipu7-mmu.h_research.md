# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-mmu.h

Source group: `group-003338-2eb20bddb025`
Grouped report: `Docs/researches/groups/group-003338-2eb20bddb025_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-mmu.h`
- Purpose: MMU register/offset catalog and public API/types for IPU7/IPU7P5/IPU8 MMU instances.
- Important symbols: large families of `IPU7_*`, `IPU7P5_*`, `IPU8_*` offsets and stream counts describe MMU/UAO/ZLX hardware layouts per generation; `struct ipu7_mmu_info` holds software page-table state; `struct ipu7_mmu` holds hardware instances and ready/trash-buffer state.
- Configuration/ABI relevance: `ISYS_MMID` and `PSYS_MMID` distinguish subsystem MMU domains; register offsets like `MMU_REG_PAGE_TABLE_BASE_ADDR`, `MMU_REG_INVALIDATE_*`, and `ZLX_REG_*` are the programming ABI for `ipu7_mmu_hw_init()`.
- Integration role: consumed by MMU core plus variant setup code elsewhere.
- Risks: this header is highly table-driven and easy to mismatch with silicon generation; incorrect stream counts or offsets would silently misprogram TLB/ZLX blocks.
- Study notes: the per-generation differences suggest the same MMU core code is parameterized entirely by `ipu7_hw_variants`.
