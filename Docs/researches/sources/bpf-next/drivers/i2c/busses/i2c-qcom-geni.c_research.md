# Research: sources/bpf-next/drivers/i2c/busses/i2c-qcom-geni.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-qcom-geni.c`
- Purpose: Qualcomm GENI Serial Engine I2C master driver supporting FIFO/SE-DMA mode and GPI DMA mode, runtime PM, ICC bandwidth voting, OF and ACPI enumeration, and a master-hub variant.
- Important symbols/config: `struct geni_i2c_dev` carries current message state, completions, DMA channels, selected clock-timing tuple, and mode flags; clock programming comes from `geni_i2c_clk_map_*` tables and `qcom_geni_i2c_conf()`; transfer paths split between `geni_i2c_fifo_xfer()` and `geni_i2c_gpi_xfer()`, with detailed IRQ error mapping in `geni_i2c_irq()` and abort/reset helpers for DMA state machines.
- Dependencies/integration/risks: depends heavily on the Qualcomm GENI SE framework (`geni_se_*`, ICC helpers, firmware loading, DMA helpers) plus optional GPI DMA channels `"tx"`/`"rx"`; tricky areas are timeout cleanup, multi-descriptor GPI write optimization, interaction between DMA completions and `done`, and the fact that FIFO/DMA mode selection depends on hardware capability bits or descriptor data rather than a single static policy.
