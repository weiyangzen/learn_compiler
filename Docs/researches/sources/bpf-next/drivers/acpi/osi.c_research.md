# Research: sources/bpf-next/drivers/acpi/osi.c

Source group: `group-001033-764b7855e8f0`
Grouped report: `Docs/researches/groups/group-001033-764b7855e8f0_research.md`

## `sources/bpf-next/drivers/acpi/osi.c`
- Purpose: implements kernel policy for `_OSI` responses, including boot-parameter handling, DMI-based quirks, and runtime ACPICA interface installation/removal.
- Important symbols/config: `acpi_osi_setup()`, `acpi_osi_setup_late()`, `acpi_osi_handler()`, `acpi_osi_is_win8()`, `osi_setup` boot parser, and the DMI quirk table for Windows/Linux/Darwin behavior.
- Dependencies/integration, risks, study notes: integrates with ACPICA global OSI state, DMI matching, and Apple platform detection; visible risk is the duplicated `osi_config` definition in this snippet, plus behavior is highly order-sensitive between default disabling, cmdline overrides, and DMI callbacks.
