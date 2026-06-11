# Research: sources/bpf-next/drivers/ntb/hw/epf/Makefile

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/hw/epf/Makefile`
Build rule for the EPF NTB backend.

Important symbols/configuration:
- `obj-$(CONFIG_NTB_EPF) += ntb_hw_epf.o`

Dependencies/integration:
- Single-object backend.

Risks:
- None.

Study notes:
- Confirms implementation locality.
