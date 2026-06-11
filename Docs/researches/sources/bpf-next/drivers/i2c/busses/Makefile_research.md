# Research: sources/bpf-next/drivers/i2c/busses/Makefile

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/busses/Makefile`
Purpose: object manifest for all concrete bus drivers. It conditionally builds dozens of PCI/platform/USB/ISA/virtual drivers and some composite objects.

Important symbols/configuration: plain mappings (`obj-$(CONFIG_I2C_ALI1535) += i2c-ali1535.o`), composite builds (`i2c-at91-y`, `i2c-designware-core-y`, `i2c-stm32f7-drv-y`, `i2c-octeon-y`), and `ccflags-$(CONFIG_I2C_DEBUG_BUS) := -DDEBUG`. Integration role: binds Kconfig selections to driver binaries and shared object composition. Risk/study note: a few configs intentionally reuse common objects across distinct drivers (`i2c-viai2c-common.o`, `i2c-pasemi-core.o`, `i2c-octeon-core.o`), which is useful when tracing shared behavior.
