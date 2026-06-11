# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/regs.h

Source group: `group-002835-f703c277e84c`
Grouped report: `Docs/researches/groups/group-002835-f703c277e84c_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/regs.h`
- Purpose: defines the MT7615-family register namespace, logical base IDs, remap helpers, and a large set of bitfields/macros spanning HIF, DMA, MAC, WTBL, MIB, EFUSE, LED, UDMA, and antenna/PTA blocks.
- Important symbols/config: `enum mt7615_reg_base` aligns with transport-specific `reg_map[]`; macros like `MT_HIF()`, `MT_WF_RMAC()`, `MT_WTBL_OFF()` convert logical blocks into chip-specific addresses using `dev->reg_map`.
- Integration role: shared low-level contract for all MT7615-family C files; bus code uses it for IRQ/DMA/reset, MAC code for WTBL/rate programming, EEPROM code for EFUSE, and testmode for RF/antenna control.
- Dependencies: assumes in-scope `dev`; combines Linux bitfield macros (`BIT`, `GENMASK`, `FIELD_PREP` at call sites) with chip-specific constants.
- Risks: duplicated macro names like `MT_HIF0_MIN_QUOTA` are context-sensitive; wrong base table selection or misuse of `dev->reg_map` yields silent register corruption.
- Study notes: do not read linearly; group by subsystem when studying, especially HIF/interrupt, WTBL, and UDMA/SDIO blocks.
