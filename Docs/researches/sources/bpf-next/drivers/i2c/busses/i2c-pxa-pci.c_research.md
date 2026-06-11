# Research: sources/bpf-next/drivers/i2c/busses/i2c-pxa-pci.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-pxa-pci.c`
- Purpose: PCI-to-platform glue for Intel CE4100, exposing each BAR as a separate `"ce4100-i2c"` platform device handled by the main PXA I2C driver.
- Important symbols/config: `add_i2c_device()` creates memory and IRQ resources from a BAR, matches the BAR against child DT nodes, and passes `struct i2c_pxa_platform_data` with optional `fast_mode` when the child has a `fast-mode` property; probe enables the PCI function and creates three child devices.
- Dependencies/integration/risks: depends on DT children hanging off the PCI device node, and on `i2c-pxa.c` supporting platform ID `"ce4100-i2c"`/`REGS_CE4100`; if DT resources do not exactly match BAR ranges, probe fails for that BAR, so the DT-to-BAR matching logic is the key study point.
