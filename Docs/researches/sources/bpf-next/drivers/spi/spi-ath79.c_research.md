# Research: sources/bpf-next/drivers/spi/spi-ath79.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-ath79.c`
- Purpose: Atheros AR71xx/AR724x/AR913x SPI controller driver implemented primarily as `spi_bitbang` over GPIO-style controller pins, with one special fast-read `spi-mem` shortcut.
- Important symbols: `struct ath79_spi` embeds `spi_bitbang`, cached IOC base, saved CTRL register, MMIO base, and delay calibration; `ath79_spi_txrx_mode0()` bit-bangs mode 0 by toggling `DO` and `CLK`; `ath79_spi_chipselect()` edits IOC CS bits; `ath79_exec_mem_op()` bypasses bitbang for hardware-CS0 fast reads.
- Configuration details: controller only defines a mode-0 bitbang routine; `rrw_delay` is derived from AHB clock and used to compensate MMIO access overhead; `spi-mem` fast path only accepts opcode `0x0b`, read direction, 3-byte address, 1 dummy byte, and hardware CS0 without GPIO CS.
- Dependencies/integration: uses SPI bitbang core, MMIO resource, enabled `"ahb"` clock, GPIO descriptor chip selects, and DT compatible `qca,ar7100-spi`.
- Risks: general transfers are software-driven and slow; `spi-mem` path hardcodes a very narrow protocol shape; only one transfer mode is implemented in bitbang (`SPI_MODE_0`), so broader mode support is absent in visible code.
- Study notes: this file separates “slow generic SPI via bit-banging” from “fast direct flash read via memory window.” That split is the key architectural point.
