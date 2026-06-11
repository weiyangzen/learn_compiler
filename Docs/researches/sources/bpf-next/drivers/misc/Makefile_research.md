# Research: sources/bpf-next/drivers/misc/Makefile

Source group: `group-002299-bba1fd6a6af9`
Grouped report: `Docs/researches/groups/group-002299-bba1fd6a6af9_research.md`

## `sources/bpf-next/drivers/misc/Makefile`
- Purpose: build wiring for `drivers/misc`, mapping Kconfig symbols to object files or subdirectories.
- Important symbols/configuration: the AD525X stack is split into `obj-$(CONFIG_AD525X_DPOT) += ad525x_dpot.o`, `obj-$(CONFIG_AD525X_DPOT_I2C) += ad525x_dpot-i2c.o`, and `obj-$(CONFIG_AD525X_DPOT_SPI) += ad525x_dpot-spi.o`. There are also unconditional subdir builds (`obj-y += eeprom/`, `cb710/`, `lis3lv02d/`, etc.) and composite-object rules such as `lan966x-pci-objs`.
- Dependencies/integration: directly consumes the symbols defined in `drivers/misc/Kconfig`. For modular builds this file determines final module composition and object naming.
- Risks: this file is easy to drift out of sync with Kconfig if symbol names change; the visible slice already mixes many styles (`obj-y`, `obj-$(CONFIG_...)`, composite `*-objs`). Research-wise, it only tells you build inclusion, not runtime dependencies.
- Study notes: for the AD525X drivers, the bus shims are separate compilation units layered on top of a common core object, which matches the source split in the provided transport files.
