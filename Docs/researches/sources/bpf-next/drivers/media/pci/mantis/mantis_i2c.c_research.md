# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_i2c.c

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_i2c.c`
- **Purpose/integration:** Bridge-local I2C adapter implementation for tuners/demods/EEPROM. `mantis_i2c_xfer()` supports a special byte-mode combined write/read path for certain boards and otherwise uses per-message `mantis_i2c_read()` / `mantis_i2c_write()` routines that program `MANTIS_I2CDATA_CTL` and poll interrupt-status bits.
- **Risks/study notes:** Transfers are busy-polled with up to `TRIALS` iterations and no sleep, so failure modes are CPU-expensive. The driver masks `MANTIS_INT_I2CDONE` interrupts and still polls status directly, making the IRQ wakeup path mostly unused here. Byte-mode activation depends on `hwconfig->i2c_mode`, so `vp3030_config` is the visible special case.
