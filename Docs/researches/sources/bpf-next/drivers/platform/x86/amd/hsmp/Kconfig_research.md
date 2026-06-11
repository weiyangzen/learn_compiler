# Research: sources/bpf-next/drivers/platform/x86/amd/hsmp/Kconfig

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/Kconfig`
- Purpose: config menu for AMD HSMP common code plus ACPI and legacy platform transports.
- Key symbols/config: hidden core symbol `AMD_HSMP`; selectable frontends `AMD_HSMP_ACPI` and `AMD_HSMP_PLAT`, both `select AMD_HSMP`; ACPI frontend depends on `ACPI`.
- Dependencies/integration: separates transport/probing strategy from the shared HSMP mailbox logic.
- Risks/study notes: both frontends can be enabled, so common code must tolerate either path controlling global state.
