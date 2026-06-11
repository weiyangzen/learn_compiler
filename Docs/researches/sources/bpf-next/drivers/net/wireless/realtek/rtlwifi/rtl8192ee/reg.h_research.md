# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/reg.h

Source group: `group-002870-09b82094e470`
Grouped report: `Docs/researches/groups/group-002870-09b82094e470_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/reg.h`
- Purpose: master register map and bitfield definition file for the RTL8192EE MAC/PCIe/BB/RF/EEPROM interface.
- Important symbols: MMIO addresses (`REG_*`), PHY/BB register offsets (`RFPGA*`, `ROFDM*`, `RTXAGC*`), EEPROM offsets (`EEPROM_*`), interrupt bits (`IMR_*`), CAM/security bits, receive-control bits (`RCR_*`), and many bit masks used by `hw.c`, `phy.c`, `rf.c`, and `led.c`.
- Dependencies: effectively every implementation file in this subset depends on it; it is the hardware ABI description for the chip.
- Integration role: centralizes the constants that convert driver operations into device register programming. Without this file, the other source files are mostly unreadable magic numbers.
- Risks: very large, untyped macro namespace; duplicate or overlapping definitions exist (`MAX_MSS_DENSITY_2T` and `EEPROM_DEFAULT_LEGACYHTTXPOWERDIFF` are defined twice), and many aliases can obscure which register is actually targeted.
- Study notes: use the comment blocks and address ranges to orient yourself. The file is grouped by hardware block, which matches the bring-up flow in `hw.c` and the BB/RF programming flow in `phy.c`.
