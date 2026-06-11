# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/reg.h

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/reg.h`
- Purpose: massive register map and bitfield definition header for rtl8192ce/rtl8192c hardware.
- Important symbols/configuration: MMIO register addresses (`REG_*`), PHY/BB register offsets (`RFPGA*`, `ROFDM*`, `RCCK*`, `RTXAGC*`), RF register numbers (`RF_*`), EEPROM offsets/defaults, LLT/DMA/interrupt masks, security CAM constants, power-management bits, rate bitmaps, and numerous field masks used by all other source files.
- Dependencies: none beyond kernel `BIT()` and compile-time inclusion.
- Integration role: this is the hardware ABI description for the entire visible driver subset; every meaningful register access flows through constants here.
- Risks: very large flat namespace with aliases and duplicates (`REG_*`, shorthand names, repeated semantic names), making accidental misuse easy; comments indicate some registers are shared with related chips, so not every define is necessarily rtl8192ce-specific.
- Study notes: keep this open while reading any implementation file; the TX power, bandwidth, and init sequences are unintelligible without it.
