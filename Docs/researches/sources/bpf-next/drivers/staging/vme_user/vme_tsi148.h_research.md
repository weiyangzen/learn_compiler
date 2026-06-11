# Research: sources/bpf-next/drivers/staging/vme_user/vme_tsi148.h

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/staging/vme_user/vme_tsi148.h`
- Hardware definition header for the TSI148: declares the per-device private struct, DMA descriptor layout, register offsets, register-group arrays, and the large set of bitfield macros used by `vme_tsi148.c`.
- Important symbols/config: `struct tsi148_driver`, `struct tsi148_dma_descriptor`, `struct tsi148_dma_entry`; array constants like `TSI148_LCSR_OT[]`, `TSI148_LCSR_IT[]`, `TSI148_LCSR_DMA[]`, `TSI148_LCSR_VICR_IRQL[]`; and the full outbound/inbound/DMA/IRQ/CRCSR register map.
- Dependencies/integration: consumed directly by `vme_tsi148.c`; also depends on `vme_bridge.h` types for `flush_image`. Risks/study notes: this file is effectively the driver’s hardware ABI description, so descriptor layout, endian annotations (`__be32`), and offset arrays are the parts to audit first when debugging DMA or MMIO misprogramming.
