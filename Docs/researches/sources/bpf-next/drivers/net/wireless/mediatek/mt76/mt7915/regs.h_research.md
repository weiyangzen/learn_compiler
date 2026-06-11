# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/regs.h

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/regs.h`
- Purpose: hardware register map for MT7915/MT7916/MT798x WMAC paths; defines physical bases, per-band offsets, interrupt bits, DMA rings, MCU state registers, AFE/ADIE/SPI controls, and firmware debug/status windows.
- Important symbols: `struct mt7915_reg_desc`, `enum reg_rev`, `enum offs_rev`, `__REG()`/`__OFFS()` indirection, large macro families like `MT_WFDMA*`, `MT_MIB_*`, `MT_WF_RFCR*`, `MT_TOP_*`, `MT_ADIE_*`. These abstract generation-specific register layout differences through tables in `dev->reg`.
- Dependencies: assumes Linux bitfield helpers (`BIT`, `GENMASK`, `FIELD_PREP`) and device fields such as `dev->reg`, `dev->q_id`, `dev->wfdma_mask`, `dev->q_int_mask`; used by runtime code rather than standalone.
- Integration role: foundational ABI layer for `soc.c`, testmode, DMA/IRQ handling, firmware exception reporting, and analog/clock/power sequencing on SoC variants.
- Risks: macro-only interface hides side effects and device context requirements; many addresses differ by chip generation or band; some counters are documented clear-on-read, so misuse can race firmware statistics collection.
- Study notes: follow the address-space groups first (`PLE/PSE`, `MDP`, `TMAC/RMAC`, `WFDMA`, `TOP/CONN_INFRA`, `ADIE/SPI`), then read call sites to see which fields are configuration versus status/polling.
