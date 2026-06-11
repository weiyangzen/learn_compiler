# Research: sources/bpf-next/drivers/ntb/hw/Makefile

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/hw/Makefile`
Makefile aggregator for NTB hardware backends.

Important symbols/configuration:
- Conditionally builds `amd/`, `idt/`, `intel/`, `epf/`, and `mscc/`.

Dependencies/integration:
- Mirrors the hardware Kconfig choices.

Risks:
- None.

Study notes:
- Confirms directory-to-config mapping, e.g. `CONFIG_NTB_AMD` -> `amd/`.
