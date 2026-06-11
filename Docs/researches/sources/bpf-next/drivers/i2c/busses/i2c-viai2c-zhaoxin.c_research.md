# Research: sources/bpf-next/drivers/i2c/busses/i2c-viai2c-zhaoxin.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-viai2c-zhaoxin.c`
- Purpose: Zhaoxin-specific VIAI2C frontend adding FIFO-mode transfers, ACPI speed selection, and resume handling.
- Important symbols/config: Zhaoxin register set (`ZXI2C_*`), FIFO size 32, `struct viai2c_zhaoxin`, speed parameter table `zxi2c_speed_params_table`, and `zxi2c_quirks` with `I2C_AQ_NO_ZERO_LEN | I2C_AQ_COMB_WRITE_THEN_READ`.
- Dependencies: ACPI, common VIAI2C byte-mode helpers, IRQ sharing, and `i2c_acpi_find_bus_speed()`.
- Integration role: `zxi2c_xfer()` selects FIFO mode only for single-message transfers of length >=2 when HW supports it, otherwise falls back to common byte mode; `probe()` initializes common state, IRQ, platform-private speed settings, adapter, and ACPI linkage.
- Risks: FIFO vs byte mode switching has nuanced conditions; revision-dependent behavior (`priv->hrv`) affects when TX/RX end bits are set, so studying hardware revision semantics matters.
- Study notes: `zxi2c_get_bus_speed()` validates firmware-programmed timing against “golden” values and may override suspicious BIOS settings while logging a warning.
