# Research: sources/bpf-next/drivers/input/touchscreen/cyttsp_core.c

Source group: `group-002033-ddc1debfa24d`
Grouped report: `Docs/researches/groups/group-002033-ddc1debfa24d_research.md`

## `sources/bpf-next/drivers/input/touchscreen/cyttsp_core.c`
- Purpose: core transport-independent driver for older Cypress TTSP Gen3 parts, shared by I2C and SPI frontends.
- Important symbols: retrying bus helpers `ttsp_read_block_data()`/`write_block_data()`, bootloader control (`cyttsp_load_bl_regs()`, `cyttsp_exit_bl_mode()`), mode changes (`cyttsp_set_sysinfo_mode()`, `cyttsp_set_operational_mode()`), IRQ handler `cyttsp_irq()`, and exported `cyttsp_probe()`.
- Configuration/dependencies: uses bus callbacks from `struct cyttsp_bus_ops`, regulators `vcpin`/`vdd`, optional reset GPIO, DT/device properties `bootloader-key`, `use-handshake`, `active-distance`, `active-interval-ms`, `lowpower-interval-ms`, `touch-timeout-ms`.
- Integration role: centralizes power-on, reset, bootloader exit, MT slot reporting, input open/close, and PM logic; transport files only provide bus read/write methods and call `cyttsp_probe()`.
- Risks/study notes: `bootloader-key` is treated as mandatory here; touch packet validation is shallow and large-area/bad-packet cases simply drop all tracks; `cyttsp_enable()` assumes a failed first read is acceptable only as wakeup side effect, which is hardware-protocol specific.
