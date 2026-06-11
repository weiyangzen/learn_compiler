# Research: sources/bpf-next/drivers/acpi/arm64/Kconfig

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/Kconfig`
- Purpose: declares ARM64 ACPI feature toggles for this directory.
- Important symbols/configuration: `ACPI_AGDI` depends on `ARM_SDE_INTERFACE`; `ACPI_IORT`, `ACPI_GTDT`, `ACPI_APMT`, `ACPI_MPAM` are bools without prompts except AGDI.
- Dependencies: Kconfig-level only; controls object inclusion in the matching `Makefile`.
- Integration role: `ACPI_AGDI` is the only user-visible option here, enabling parsing and handling of the AGDI table.
- Risks: hidden bools mean enablement is likely selected elsewhere; understanding effective build coverage requires tracing higher-level Kconfig.
- Study notes: AGDI’s help text makes its operational model explicit: parse table and listen for a diagnostic dump/reset command.
