# Research: sources/bpf-next/drivers/i2c/busses/i2c-scmi.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-scmi.c`
- Purpose/integration: ACPI SMBus CMI adapter driver that exposes firmware-provided SMBus methods as a Linux `i2c_adapter`, without touching hardware registers directly.
- Important symbols/config: `struct acpi_smbus_cmi` tracks ACPI handle, method naming variant, and capability bits; transaction entry point `acpi_smbus_cmi_access()` maps Linux SMBus operations to ACPI methods `_SBR/_SBW` plus `_SBI` capability discovery; alternate IBM firmware names without leading underscores are supported.
- Risks/study notes: all behavior depends on ACPI package formats and firmware return semantics, with limited validation beyond object-type checks; only SMBus operations are supported, not raw I2C; capability probing is namespace-walk based, so missing or malformed methods fail late at runtime rather than at compile time.
