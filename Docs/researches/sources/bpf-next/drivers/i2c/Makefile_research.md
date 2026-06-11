# Research: sources/bpf-next/drivers/i2c/Makefile

Source group: `group-001906-1e1ab6e3a03c`
Grouped report: `Docs/researches/groups/group-001906-1e1ab6e3a03c_research.md`

## `sources/bpf-next/drivers/i2c/Makefile`
Purpose: build composition for the I2C core subtree. It assembles `i2c-core` from base, SMBus, and optional ACPI/OF/slave pieces, then conditionally builds helper modules and subdirectories.

Important symbols/configuration: `obj-$(CONFIG_I2C)` builds `i2c-core.o`; `i2c-core-y` lists internal objects; `obj-y += algos/ busses/ muxes/` always descends into those directories; `ccflags-$(CONFIG_I2C_DEBUG_CORE) := -DDEBUG` enables debug code paths. Integration role: this is the central link map connecting Kconfig selections to actual objects. Risk/study note: some functionality is split between always-linked pieces and separately selectable helper modules (`i2c-smbus`, `i2c-dev`, `i2c-mux`), so symbol availability depends on both core and helper config.
