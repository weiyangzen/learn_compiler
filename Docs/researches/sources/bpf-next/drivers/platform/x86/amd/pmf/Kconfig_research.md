# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/Kconfig

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/Kconfig`
- Purpose: config for AMD PMF and optional verbose debugging.
- Key symbols/config: `AMD_PMF` depends on `ACPI`, `PCI`, `POWER_SUPPLY`, `AMD_NODE`, `TEE`, `AMDTEE`, `AMD_SFH_HID`, `HAS_IOMEM`; selects `ACPI_PLATFORM_PROFILE`. `AMD_PMF_DEBUG` enables extra logging.
- Dependencies/integration: signals PMF is tightly coupled to ACPI, SMU MMIO, power-supply notifications, SFH sensors, and TEE-backed Smart PC features.
- Risks/study notes: dependency chain is large, so probe failures can reflect missing ecosystem components rather than PMF logic alone.
