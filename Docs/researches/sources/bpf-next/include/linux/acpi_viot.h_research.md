# Research: sources/bpf-next/include/linux/acpi_viot.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/acpi_viot.h`
- Purpose: ACPI VIOT initialization and per-device IOMMU configuration entrypoints.
- Important symbols/configuration: `acpi_viot_early_init()`, `acpi_viot_init()`, and `viot_iommu_configure()` exist under `CONFIG_ACPI_VIOT`; otherwise they are inert stubs or `-ENODEV`.
- Dependencies/integration: depends on ACPI core and generic `struct device`.
- Risks: callers must distinguish early/init-time ordering requirements from per-device runtime configuration.
- Study notes: the split between early and normal init suggests VIOT may affect bus-enumeration-time address translation setup.
