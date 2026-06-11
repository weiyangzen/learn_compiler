# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-controls.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-controls.h`
- Purpose: tiny declaration header exporting `cx18_cxhdl_ops`.
- Integration role: included where the cx2341x control handler is initialized.
- Study note: no local state or macros; this file exists purely to separate the callback table definition from consumers.
