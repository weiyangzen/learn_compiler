# Research: sources/bpf-next/drivers/i2c/busses/i2c-pca-platform.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-pca-platform.c`
- Purpose: platform-device variant of the PCA9564/PCA9665 driver; wraps the same algo layer but supports MMIO register spacing, optional reset GPIO, DT/property clock setup, and optional IRQs.
- Important symbols/config: `struct i2c_pca_pf_data` holds adapter/algo state; three read/write callback pairs implement 8/16/32-bit register spacing selected from `res->flags & IORESOURCE_MEM_TYPE_MASK`; `clock-frequency` or platform data fills `algo_data.i2c_clock`, and `"reset"` GPIO selects real reset vs warning-only dummy reset.
- Dependencies/integration/risks: integrates through `i2c_pca_add_numbered_bus()` and DT compatibles `"nxp,pca9564"` / `"nxp,pca9665"`; IRQ is optional and probe falls back to polling when absent; study the interrupt filter in `i2c_pca_pf_handler()` and the platform-data override order, since platform data silently supersedes property values.
