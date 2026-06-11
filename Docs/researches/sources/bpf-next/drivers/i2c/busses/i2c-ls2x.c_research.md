# Research: sources/bpf-next/drivers/i2c/busses/i2c-ls2x.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-ls2x.c`
- Purpose: Loongson LS2K/LS7A controller-mode I2C driver built around byte-at-a-time interrupt completions and firmware-provided bus timing.
- Important symbols/config: `struct ls2x_i2c_priv` contains adapter, MMIO base, parsed `i2c_timings`, and a command completion; `ls2x_i2c_adjust_bus_speed()` programs the 16-bit prescaler bytewise, and `ls2x_i2c_xfer_one()` sequences start/tx/rx/stop.
- Dependencies/integration: platform driver for DT or ACPI (`LOON0004`), completion-based IRQ handler, `i2c_parse_fw_timings()` plus `i2c_acpi_find_bus_speed()`, and runtime PM hooks that just disable/restore interrupts and reinit.
- Risks/study notes: timing register accesses must stay byte-sized per the comment; timeout or STOP failure forces `ls2x_i2c_init()` reinitialization; this is controller-only and fairly minimal, so missing advanced features are by design.
