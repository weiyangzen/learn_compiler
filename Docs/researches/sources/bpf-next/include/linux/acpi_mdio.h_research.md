# Research: sources/bpf-next/include/linux/acpi_mdio.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/acpi_mdio.h`
- Purpose: ACPI-aware MDIO bus registration helper.
- Important symbols/configuration: with `CONFIG_ACPI_MDIO`, `acpi_mdiobus_register()` wraps `__acpi_mdiobus_register()` and passes `THIS_MODULE`; without it, the helper falls back directly to `mdiobus_register()`.
- Dependencies/integration: integrates MDIO/PHY bus registration with ACPI fwnode discovery.
- Risks: non-ACPI fallback means drivers can call the same helper regardless of firmware description mode, but behavior differs significantly.
- Study notes: this is a compatibility shim intended to keep drivers free of explicit ACPI/non-ACPI branching.
