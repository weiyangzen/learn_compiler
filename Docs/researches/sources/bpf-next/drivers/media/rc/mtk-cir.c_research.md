# Research: sources/bpf-next/drivers/media/rc/mtk-cir.c

Source group: `group-002232-f6089d1928e0`
Grouped report: `Docs/researches/groups/group-002232-f6089d1928e0_research.md`

## `sources/bpf-next/drivers/media/rc/mtk-cir.c`
Purpose: Mediatek IR receiver controller driver using raw pulse/space capture and software decoding via rc-core. Important symbols are SoC-specific register/field tables (`mt7623_data`, `mt7622_data`), the IRQ path that unpacks 17 registers of packed widths into alternating raw events, and probe-time clock/sampling configuration using `MTK_IR_SAMPLE`. Dependencies include clocks, platform/OF, raw MMIO, and rc-core raw event handling. Risks/study notes: hardware truncates at `MTK_CHKDATA_SZ * 4` samples, so long messages may lose the tail; the driver intentionally appends a synthetic trailing space when capture fills to help decoders recover partial messages.
