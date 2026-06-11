# Research: sources/bpf-next/drivers/platform/x86/amd/pmc/Kconfig

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmc/Kconfig`
- Purpose: config for the AMD PMC suspend/S0i3 driver and optional MP2 STB support.
- Key symbols/config: `AMD_PMC` depends on `ACPI`, `PCI`, `RTC_CLASS`, `AMD_NODE`, and `SUSPEND`; `AMD_MP2_STB` depends on `AMD_PMC` and defaults to it.
- Dependencies/integration: positions PMC as notebook-oriented S2Idle support, with MP2 STB as a debug extension.
- Risks/study notes: debug facilities are built into the main driver path when configured, not isolated in a separate stack.
