# Research: sources/bpf-next/drivers/i3c/Kconfig

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/Kconfig`
- Purpose: top-level Kconfig entry for the I3C subsystem.
- Important symbols/config: `I3C` enables the core and selects `I2C`; `I3C_OR_I2C` is a helper tristate for drivers that can bind on either host type via `module_i3c_i2c_driver()`.
- Dependencies: `drivers/i3c/master/Kconfig` is included only when `I3C` is enabled.
- Integration role: controls whether `drivers/i3c/device.c` and `master.c` build, and whether master-controller subdrivers become selectable.
- Risks: `I3C_OR_I2C` intentionally prevents built-in drivers when `CONFIG_I3C=m`; downstream Kconfig entries must depend on it explicitly to get correct linkage behavior.
- Study notes: the help text frames I3C as backward-compatible with I2C but adds dynamic addressing, higher speed, and native interrupts.
