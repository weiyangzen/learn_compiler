# Research: sources/bpf-next/drivers/infiniband/hw/irdma/Makefile

Source group: `group-001990-b23a153ead21`
Grouped report: `Docs/researches/groups/group-001990-b23a153ead21_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/Makefile`
- Purpose: build recipe for the `irdma` kernel module.
- Important configuration: `obj-$(CONFIG_INFINIBAND_IRDMA) += irdma.o`; `irdma-objs` aggregates CM, control, hardware, verbs, PUDA/UDA, virtual channel, and utility sources; `CFLAGS_trace.o = -I$(src)` suggests `trace.o` needs local include path setup.
- Integration role: identifies the major internal subsystems by compilation unit names; useful for locating where CM (`cm.o`), verbs (`verbs.o`), and device bootstrap (`main.o`) fit.
- Risks: none in runtime logic, but object ordering reveals module composition only; no conditional object selection is visible here.
- Study notes: for this work item, `cm.o`/`cm.h` are the visible `irdma` subset, and the Makefile confirms they are first-class module components rather than auxiliary tests/tools.
