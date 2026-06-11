# Research: sources/bpf-next/drivers/ntb/Makefile

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/Makefile`
Build orchestration for the NTB subsystem.

Important symbols/configuration:
- `obj-$(CONFIG_NTB) += ntb.o hw/ test/`
- `obj-$(CONFIG_NTB_TRANSPORT) += ntb_transport.o`
- `ntb-y := core.o`
- `ntb-$(CONFIG_NTB_MSI) += msi.o`

Dependencies/integration:
- Core NTB module is always `core.o`, optionally extended by `msi.o`.
- Hardware and test subdirectories are built only with `CONFIG_NTB`.

Risks:
- None beyond normal config coupling.

Study notes:
- Useful to identify compilation units and optional MSI extension points.
