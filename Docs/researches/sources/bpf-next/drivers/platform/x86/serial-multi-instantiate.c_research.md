# Research: sources/bpf-next/drivers/platform/x86/serial-multi-instantiate.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/serial-multi-instantiate.c`
- Purpose: pseudo-driver that instantiates multiple I2C or SPI client devices from one ACPI fwnode, for firmware that describes several serial children under one ACPI node.
- Important symbols/configuration: `struct smi_node` declares bus type and per-instance type/IRQ metadata; `smi_get_irq()` abstracts GPIO/APIC/auto IRQ sourcing; static `smi_node` tables map ACPI HIDs like `BSG1160`, `CSC3551`, `INT3515`, `TXNW2781` to client lists.
- Dependencies/integration: depends on ACPI serial-bus resource enumeration, I2C and SPI core helpers, and ACPI match data. Removal unregisters all dynamically created children.
- Risks: instance arrays must match firmware resource counts exactly, including dummy placeholders for alias/nonexistent entries; auto-detect mode prefers I2C for backward compatibility, which intentionally hides possible SPI resources; IRQ optionality is encoded in flags and must align with device driver expectations.
- Study notes: the driver is a generic factory. The important thing to study is how firmware-specific tables stay declarative while `smi_i2c_probe()` and `smi_spi_probe()` do the common work.
