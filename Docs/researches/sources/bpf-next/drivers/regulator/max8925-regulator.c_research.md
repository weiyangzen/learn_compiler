# Research: sources/bpf-next/drivers/regulator/max8925-regulator.c

Source group: `group-003126-c283ff49b647`
Grouped report: `Docs/researches/groups/group-003126-c283ff49b647_research.md`

## `sources/bpf-next/drivers/regulator/max8925-regulator.c`
- Purpose: regulator subdevice driver for MAX8925, instantiated per rail from platform resources and supporting SDV/LDO rails plus SD1 suspend DVM.
- Important symbols/config: `struct max8925_regulator_info` embeds a mutable `regulator_desc` plus the voltage and enable register addresses; `max8925_set_dvm_voltage/enable/disable()` implement suspend-voltage control only for SDV descriptors via `SD1_DVM_*` constants.
- Dependencies/integration: platform probe locates the target rail by matching the platform `IORESOURCE_REG` start address to `vol_reg` in the static info array, then registers exactly one regulator for that child device.
- Risks/study notes: the static `max8925_regulator_info[]` is mutated to store `ri->i2c`, so multiple chips would share descriptor/state objects; only the resource lookup distinguishes which regulator instance a child device represents.
