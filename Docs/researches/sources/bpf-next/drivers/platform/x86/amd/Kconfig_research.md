# Research: sources/bpf-next/drivers/platform/x86/amd/Kconfig

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/Kconfig`
- Purpose: top-level AMD x86 platform-driver menu wiring subdirectories and standalone features.
- Key symbols/config: includes `hsmp`, `pmf`, `pmc`, `hfi` sub-Kconfig files; defines `AMD_3D_VCACHE`, `AMD_WBRF`, and `AMD_ISP_PLATFORM`.
- Dependencies/integration: all entries are ACPI-gated except where submenus add more constraints; `AMD_ISP_PLATFORM` additionally depends on `I2C` and `X86_64`.
- Risks/study notes: this file only exposes build-time policy; behavior of features is elsewhere, but it establishes that several AMD drivers are intended to be optional modules.
