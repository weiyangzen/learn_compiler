# Research: sources/bpf-next/drivers/infiniband/hw/erdma/Makefile

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/Makefile`
This is the ERDMA object composition list. `obj-$(CONFIG_INFINIBAND_ERDMA)` builds `erdma.o`, with `erdma-y` linking `erdma_cm.o`, `erdma_main.o`, `erdma_cmdq.o`, `erdma_cq.o`, `erdma_verbs.o`, `erdma_qp.o`, and `erdma_eq.o`. Its integration role is simple but useful for code reading order: control plane first (`main/cmdq/eq`), then CM/QP/CQ/verbs.
