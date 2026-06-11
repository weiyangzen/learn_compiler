# Research: sources/bpf-next/drivers/ntb/hw/idt/Makefile

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/hw/idt/Makefile`
Build rule for the IDT NTB backend.

Important symbols/configuration:
- `obj-$(CONFIG_NTB_IDT) += ntb_hw_idt.o`

Dependencies/integration:
- Ties the IDT backend to its config symbol.

Risks:
- None.

Study notes:
- Only the build hook is visible here; implementation is outside this work item.
