# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/regs.h

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/regs.h`
- Purpose: register map and bitfield definitions for MT7601U/MT76xx hardware blocks.
- Important symbols: USB DMA/FCE/PBF/MAC/RF/BBP/EDCA/TX power registers, e.g. `MT_USB_DMA_CFG`, `MT_RF_CSR_CFG`, `MT_BBP_CSR_CFG`, `MT_TX_ALC_CFG_*`, `MT_MAC_SYS_CTRL`.
- Integration role: foundational hardware ABI for all MT7601U C files; `FIELD_PREP/FIELD_GET` use these masks for packed register access.
- Risks/study notes: this file is effectively silicon documentation encoded as macros. A malformed mask or offset breaks multiple call sites silently. There is at least one suspicious incomplete macro line: `#define MT_TXOP_CTRL` with no value, likely harmless if unused but worth noting.
