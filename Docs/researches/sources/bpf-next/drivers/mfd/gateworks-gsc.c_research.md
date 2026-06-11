# Research: sources/bpf-next/drivers/mfd/gateworks-gsc.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/gateworks-gsc.c`
- Purpose: I2C MFD core for the Gateworks System Controller, exposing regmap access, IRQs, sysfs status, and timed powerdown control.
- Important symbols/config: custom regmap bus retries SMBus byte accesses up to `I2C_RETRIES`; `gsc_irq_chip` maps one IRQ-status register; sysfs attributes expose `fw_version`, `fw_crc`, and writable `powerdown`.
- Dependencies/integration: uses one primary I2C address plus a dummy HWMON address (`GSC_HWMON`), parent IRQ with `devm_regmap_add_irq_chip()`, and DT children via `devm_of_platform_populate()`.
- Risks: `gsc_write()` and `gsc_read()` always return `0` even if all retries failed, so regmap callers can silently see success and stale/garbage data; sysfs powerdown path ignores conversion/write failures after `kstrtol()`.
- Study notes: `gsc_powerdown()` writes a little-endian 32-bit delay into `GSC_TIME_ADD` then arms sleep bits in `GSC_CTRL_1`.
