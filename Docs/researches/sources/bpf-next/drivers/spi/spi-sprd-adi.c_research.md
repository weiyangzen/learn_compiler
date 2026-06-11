# Research: sources/bpf-next/drivers/spi/spi-sprd-adi.c

Source group: `group-003310-9cfcc752a6c0`
Grouped report: `Docs/researches/groups/group-003310-9cfcc752a6c0_research.md`

## `sources/bpf-next/drivers/spi/spi-sprd-adi.c`
- Purpose: Spreadtrum ADI bus controller driver exposing PMIC-style register reads/writes through the SPI framework, plus optional reboot/watchdog handling.
- Important symbols: `struct sprd_adi` holds controller base, slave virtual/physical windows, optional hwspinlock, and SoC-specific `sprd_adi_data`; `sprd_adi_read()` and `sprd_adi_write()` serialize access, validate register ranges, and use controller-specific readback checks (`sprd_adi_read_check_r2/r3`); `sprd_adi_restart()` programs PMIC watchdog reset reason and starts reset.
- Dependencies/config: depends on platform MMIO, optional hwspinlock, OF property `sprd,hw-channels`, restart handler registration, and SoC match data (`sc9860`, `sc9863`, `ums512`).
- Integration role: registers as a half-duplex SPI controller whose transfers are really register transactions against an attached PMIC/ADI fabric, not generic serial streams.
- Risks/study notes: transfer ABI is unusual: RX buffer must initially contain the register address and TX buffer must contain `[reg, val]`; correctness relies on lock discipline and address-window math; watchdog reset behavior is compiled around `CONFIG_SPRD_WATCHDOG`.
