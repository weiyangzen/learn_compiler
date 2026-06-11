# Research: sources/bpf-next/arch/mips/include/asm/sn/sn0/hubio.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hubio.h`
- Purpose: register and bitfield definitions for the SN0 hub I/O interface, including widget control/status, LLP, ITTE/PRB/CRB/BTE machinery, and performance counters.
- Important symbols: readable aliases like `IIO_WIDGET_*`, BTE register families, CRB register unions (`icrba_t`, `icrbb_t`, `icrbc_t`, `icrbd_t`), ITTE/PRTE constants, and widget-count/window constants.
- Integration: the hardware contract for hub-side I/O subsystem management, error handling, and DMA engine control.
- Risks/study notes: comments explicitly warn CRB writes are dangerous unless the subsystem is quiesced. There are visible typos/fragility signals: `IIO_WCR_WID_GET` references `III_WCR`, and field aliases/multiple hub-revision unions imply code must know which silicon format applies.
