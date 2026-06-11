# Research: sources/bpf-next/drivers/dma/bestcomm/bcom_gen_bd_rx_task.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/bestcomm/bcom_gen_bd_rx_task.c`
- Purpose: Embedded microcode for generic buffer-descriptor receive tasks.
- Key symbols/config: compact descriptor set with small VAR/INC footprint, reflecting a more generic FIFO-to-memory receive engine.
- Dependencies/integration/risk: loaded by `bcom_gen_bd_rx_reset()` and parameterized by caller-selected initiator/IPR; risk is the same ABI rigidity between array layout and the var/inc structs.
