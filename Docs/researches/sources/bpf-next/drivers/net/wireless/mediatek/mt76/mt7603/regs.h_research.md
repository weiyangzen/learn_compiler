# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/regs.h

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7603/regs.h`
Purpose: register map and bitfield catalog for MT7603 hardware blocks: MCU remap, HIF/WPDMA, PSE, PHY/AGG/DMA/ARB/TMAC/RMAC/SEC, LPON timing, WTBL layout, MIB counters, LED, EFUSE, and physical address windows.

Important symbols/configuration:
- Address-space partitioning macros such as `MT_HIF()`, `MT_PSE()`, `MT_WF_PHY()`, `MT_WF_AGG()`, `MT_WF_ARB()`, `MT_WF_TMAC()`, `MT_WF_RMAC()`.
- Interrupt/DMA control: `MT_INT_*`, `MT_WPDMA_GLO_CFG_*`, ring bases, scheduler registers.
- WTBL layout is detailed down to word/bit level (`MT_WTBL1_W*`, `MT_WTBL2_W*`, `MT_WTBL_RIUCR*`), which is critical for rate/key/BA programming.
- EEPROM/EFUSE and LED registers expose non-MAC subsystems used during init and board integration.

Dependencies:
- Uses kernel bitfield macros `BIT`, `GENMASK`, and constants from `mt7603.h` for WTBL sizing math.

Integration role:
- Hardware contract consumed by virtually every MT7603 implementation file.
- The PCIe remap constants support indirect access to higher physical register regions.

Risks:
- This file contains visible typos: `GENAMSK` in `MT_WTBL2_W5_FAIL_COUNT_RATE1` and `MT_WTBL2_W13_AVG_RCPI2`. If not defined elsewhere, those macros are compile-breaking.
- Many macros encode overlapping bit semantics; misuse can corrupt WTBL or DMA configuration without type safety.
- Physical/remapped address separation is subtle; callers must know when `mt7603_reg_map()` is required.

Study notes:
- Read by subsystem: DMA/HIF first, then RMAC/TMAC/AGG, then WTBL.
- WTBL definitions pair naturally with rate/key code in MAC implementations.
