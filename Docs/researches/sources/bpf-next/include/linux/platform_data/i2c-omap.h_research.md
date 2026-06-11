# Research: sources/bpf-next/include/linux/platform_data/i2c-omap.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/i2c-omap.h`
Purpose: OMAP I2C controller platform-data contract for legacy board code. Key symbols: `OMAP_I2C_IP_VERSION_{1,2}`, feature flags such as `NO_FIFO`, `SIMPLE_CLOCK`, bus-shift bits, and `struct omap_i2c_bus_platform_data { clkrate, rev, flags, set_mpu_wkup_lat }`. Depends on `platform_device.h`/`struct device`; integration role is passing SoC-specific IP-version and register-layout quirks into the OMAP I2C driver. Risks/study: the comment warns ID registers cannot distinguish V1 vs V2, so wrong `rev`/flags will misprogram registers; note the bus-shift encoding uses bit flags plus `__SHIFT`.
