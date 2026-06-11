# Research: sources/bpf-next/drivers/ntb/hw/amd/Kconfig

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/hw/amd/Kconfig`
Kconfig entry for the AMD NTB backend.

Important symbols/configuration:
- `NTB_AMD`: tristate, depends on `X86_64`.
- Help text scopes support to capable Zeppelin hardware.

Dependencies/integration:
- Builds the AMD PCIe NTB hardware driver when enabled.

Risks:
- Architecture-locked to x86_64.

Study notes:
- Small but important: platform support is intentionally narrow.
