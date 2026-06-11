# Research: sources/bpf-next/drivers/video/fbdev/matrox/i2c-matroxfb.c

Source group: `group-003487-5a8f85886551`
Grouped report: `Docs/researches/groups/group-003487-5a8f85886551_research.md`

## `sources/bpf-next/drivers/video/fbdev/matrox/i2c-matroxfb.c`
Purpose: registers software-bitbanged I2C buses present on Matrox cards for DDC and Maven TV encoder access. Important symbols: GPIO masks (`MAT_CLK`, `DDC1_*`, `DDC2_*`), `struct matroxfb_dh_maven_info`, `i2c_bus_reg()`, `i2c_matroxfb_probe()/remove()`, and the `matroxfb_driver` plugin record. Dependencies/integration: uses DAC GPIO registers, Linux `i2c-algo-bit`, and the base driver’s `matroxfb_register_driver()` hook; optionally instantiates a scanned `"maven"` I2C device at `0x1b`. Risks/study notes: GPIO direction/data programming is very stateful, comments note interference from XFree touching GENIO registers, and failures on secondary/Maven buses are non-fatal by design.
