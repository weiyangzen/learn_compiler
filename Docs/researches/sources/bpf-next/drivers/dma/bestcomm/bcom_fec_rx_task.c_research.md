# Research: sources/bpf-next/drivers/dma/bestcomm/bcom_fec_rx_task.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/bestcomm/bcom_fec_rx_task.c`
- Purpose: Embedded BestComm microcode for FEC receive.
- Key symbols/config: same header-plus-descriptor format; comments annotate descriptor semantics and the trailing default VAR/INC slots.
- Dependencies/integration/risk: loaded by `bcom_fec_rx_reset()` which overwrites selected vars/inc fields before enabling the task; study note is that correctness depends on the struct field order in `fec.c` matching the microcode’s expected VAR indices.
