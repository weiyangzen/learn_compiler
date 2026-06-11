# Research: sources/bpf-next/drivers/mfd/intel_quark_i2c_gpio.c

Source group: `group-002290-f3c9eac0a4b1`
Grouped report: `Docs/researches/groups/group-002290-f3c9eac0a4b1_research.md`

## `sources/bpf-next/drivers/mfd/intel_quark_i2c_gpio.c`
Purpose: splits a single Intel Quark PCI function into DesignWare I2C and DW APB GPIO child devices, while also fabricating clock and software-node metadata they need.  
Important symbols/configuration: DMI-driven I2C timing nodes, GPIO node group with portA properties, fixed 33 MHz I2C clock registration, mutable placeholder resources, and two `mfd_cell`s with ACPI `_ADR` matching.  
Dependencies/integration: uses PCI, MFD, `clkdev`, `software_node_register_node_group()`, and children `"i2c_designware"` / `"gpio-dwapb"`.  
Risks/study notes: resource arrays and cell metadata are file-static and mutated at probe time; that is simple but assumes one device instance or at least non-overlapping lifetime expectations.
