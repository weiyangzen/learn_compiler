# Research: sources/bpf-next/drivers/i2c/busses/i2c-at91-master.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-at91-master.c`
- Purpose: AT91 master-mode engine, including clock/filter programming, IRQ-driven transfers, DMA offload, optional FIFO/alt-command usage, and bus recovery setup.
- Important symbols/config: `at91_calc_twi_clock()`, `at91_do_twi_transfer()`, `at91_twi_xfer()`, `atmel_twi_interrupt()`, DMA helpers/callbacks, `at91_twi_quirks`, DT properties `atmel,fifo-size`, `i2c-digital-filter`, `i2c-analog-filter`, and alt-command limit `AT91_I2C_MAX_ALT_CMD_DATA_SIZE`.
- Dependencies/integration: uses generic I2C core timing parsing (`i2c_parse_fw_timings`), runtime PM from core, DMAEngine channels `"tx"`/`"rx"`, bus recovery via CLEAR command or pinctrl-backed GPIO recovery, and the shared device state from [i2c-at91.h].
- Risks/study notes: large comment blocks document real HW races around `TXCOMP`, `NACK`, DMA, and stop timing; read DMA intentionally leaves the last two bytes to CPU unless alt-command mode is active; error handling flushes DMA/FIFO/LOCK then calls `i2c_recover_bus()`, so recovery semantics depend on SoC feature flags.
