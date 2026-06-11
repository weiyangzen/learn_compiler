# Research: sources/bpf-next/drivers/acpi/property.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/property.c`
- Purpose: parses ACPI `_DSD` properties and subnodes into Linux `fwnode` abstractions, including property lookup, graph/reference resolution, and child-node enumeration.
- Important symbols: GUID tables `prp_guids`, `ads_guid`, `buffer_prop_guid`; lifecycle functions `acpi_init_properties()` / `acpi_free_properties()`; query APIs `acpi_dev_get_property()`, `acpi_node_prop_get()`, `__acpi_node_get_property_reference()`; fwnode ops are emitted by `DECLARE_ACPI_FWNODE_OPS`.
- Dependencies: ACPICA object typing/evaluation, firmware-node core, device graph helpers, and ACPI data-node infrastructure from `internal.h`.
- Integration role: this is the ACPI-side equivalent of Device Tree property plumbing, making `_DSD` data accessible through generic property and graph APIs used by many subsystems.
- Risks: the file intentionally treats several property GUIDs as interchangeable, which simplifies handling but admits combinations firmware specs would consider invalid; embedded package references lose original AML scope, so relative-path subnode references are intentionally rejected there.
- Study notes: buffer properties are special-cased by evaluating named ACPI objects into actual buffer-valued properties; reference properties support both `LocalReference` objects and string pathnames, and can carry integer arguments after each reference.
