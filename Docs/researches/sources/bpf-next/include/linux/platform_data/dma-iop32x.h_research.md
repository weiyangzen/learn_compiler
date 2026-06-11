# Research: sources/bpf-next/include/linux/platform_data/dma-iop32x.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/dma-iop32x.h`
- Internal/platform-facing definitions for Intel IOP32x/IOP33x ADMA.
- Important symbols: slot sizing/debug macros, device IDs (`DMA0_ID`, `DMA1_ID`, `AAU_ID`), and core structs `iop_adma_device`, `iop_adma_chan`, `iop_adma_desc_slot`, plus `iop_adma_platform_data`.
- Dependencies: DMAEngine, interrupts, basic types. The channel/descriptor structs embed list heads, tasklets, and async-tx descriptors.
- Integration role: this is closer to driver-internal ABI than simple board data; it describes descriptor pool organization and capability masks used by the ADMA engine.
- Risks/study notes: descriptor grouping and slot math are central here (`IOP_ADMA_SLOT_SIZE`, `iop_hw_desc_slot_idx`). The `iop_paranoia()` macro can turn debug-only conditions into `BUG_ON()`.
