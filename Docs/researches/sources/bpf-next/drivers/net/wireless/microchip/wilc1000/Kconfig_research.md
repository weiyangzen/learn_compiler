# Research: sources/bpf-next/drivers/net/wireless/microchip/wilc1000/Kconfig

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/wilc1000/Kconfig`
- Purpose: configuration options for the WILC1000/WILC3000 driver family and transport-specific frontends.
- Important symbols/configuration: core `WILC1000`, transport options `WILC1000_SDIO` and `WILC1000_SPI`, plus `WILC1000_HW_OOB_INTR` for SDIO out-of-band interrupts.
- Dependencies: SDIO requires `CFG80211 && INET && MMC`; SPI requires `CFG80211 && INET && SPI` and selects `CRC7`/`CRC_ITU_T`.
- Integration role: determines which transport objects from the Makefile are linked.
- Risks/study notes: help text still uses Atmel branding although code/module names are Microchip.
