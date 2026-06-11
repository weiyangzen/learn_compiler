# Research: sources/bpf-next/drivers/acpi/Kconfig

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/Kconfig`
- Purpose: ACPI feature matrix for the kernel. It defines the top-level `ACPI` option, architecture gates, helper booleans, and many driver/library/module toggles.
- Important symbols/configuration: `menuconfig ACPI`, large dependency fan-out (`select` of `PNP`, `FIRMWARE_TABLE`, `CRC32`, etc.), major suboptions like `ACPI_PROCESSOR`, `ACPI_THERMAL`, `ACPI_CONFIGFS`, `ACPI_PFRUT`, `ACPI_PCC`, `ACPI_FFH`, `ACPI_MRRM`, and nested `source` inclusions.
- Dependencies/integration: this file controls which `drivers/acpi/*` objects build and whether they are built-in or modules. Several options are arch-specific or depend on subsystems like `THERMAL`, `PCC`, `DEBUG_FS`, `MEMORY_HOTPLUG`.
- Risks/study notes: defaults are intentionally broad on x86. Some options expose high-privilege firmware interfaces (`ACPI_CONFIGFS`, debugger, table override), and several toggles are pure infrastructure booleans consumed by other ACPI code rather than end-user visible features.
