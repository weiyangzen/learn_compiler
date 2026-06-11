# Research: sources/bpf-next/drivers/i2c/busses/i2c-via.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-via.c`
- Purpose: VIA 82C586B southbridge GPIO-based I2C driver using port I/O and `i2c-algo-bit`.
- Important symbols/config: PM config offsets (`PM_CFG_*`), GPIO-derived line registers (`I2C_DIR/OUT/IN`), and the open-drain emulation trick of toggling direction rather than data.
- Dependencies: PCI config-space access, legacy I/O port region management, and `i2c-algo-bit`.
- Integration role: `probe()` picks PM base register by silicon revision, reserves the GPIO I/O window, initializes SCL/SDA low in output/data registers, and registers a single global `vt586b_adapter`.
- Risks: singleton global state (`pm_io_base`, static adapter) means only one controller is supported; correctness depends on undocumented GPIO electrical behavior noted in comments.
- Study notes: “high” is implemented by setting the pin to input and relying on pull-ups, which is the key hardware-specific detail for understanding the bit-bang callbacks.
