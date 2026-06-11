# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/reg.h

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/reg.h`
- Purpose: master RTL8188EE register/bitfield map for MAC, BB, RF, EFUSE/EEPROM, DMA, interrupt, WoL, and power-control programming. This is the chip ABI surface used by almost every other file here.
- Important symbols: register offsets like `REG_*`, RF/BB addresses like `ROFDM*`/`RFPGA*`/`RF_*`, interrupt masks `IMR_*`/`HSIMR_*`, receive config bits `RCR_*`, EEPROM layout constants `EEPROM_*`, and descriptor/power-related masks such as `RFREG_OFFSET_MASK`, `MASKDWORD`, `BW_OPMODE_*`.
- Dependencies/integration: depends on kernel `BIT()` and is consumed directly by `rf.c`, `sw.c`, `trx.c`, and common 8192C code for low-level MMIO/RF/BB access.
- Risks/study notes: the header contains duplicate definitions (`REG_USB_*`, `MAX_MSS_DENSITY_*`, `EEPROM_DEFAULT_LEGACYHTTXPOWERDIFF`), spelling inconsistencies (`REG_BB_ACCEESS_CTRL`), and some macros with trailing semicolons (`_SIFS_CCK_TRX`, `_SIFS_OFDM_TRX`) that are easy to misuse in expressions. Treat it as authoritative but noisy silicon metadata.
