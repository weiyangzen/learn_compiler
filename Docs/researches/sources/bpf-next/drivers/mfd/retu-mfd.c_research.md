# Research: sources/bpf-next/drivers/mfd/retu-mfd.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/retu-mfd.c`
- Purpose: legacy Nokia Retu/Tahvo MFD driver using custom SMBus-word regmap access, regmap-irq, and child device creation.
- Important symbols/config: `retu_data[]` selects chip name, companion name, IRQ chip, and child list based on I2C address 1 vs 2; exported helpers `retu_read()`/`retu_write()` serialize register access with a mutex; separate regmap-irq chips are defined for Retu power-button IRQ and Tahvo VBUS IRQ.
- Dependencies: I2C SMBus, regmap with custom `regmap_bus`, MFD core, regmap-irq, and public `<linux/mfd/retu.h>`.
- Integration role: probe derives device personality from I2C address, reads ASIC revision, masks interrupts, adds the regmap IRQ chip, registers children, and optionally installs a global `pm_power_off` handler for the base Retu device.
- Risks: `retu_power_off()` intentionally never returns after expiring the watchdog, leaving the trailing mutex unlock unreachable; chip selection by I2C address is rigid; only one Retu instance can own global poweroff.
- Study notes: the regmap bus is noteworthy because each logical register read/write is implemented with `i2c_smbus_read_word_data()` / `write_word_data()`, and the driver keeps values in native-endian 16-bit regmap format.
