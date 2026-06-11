# Research: sources/bpf-next/drivers/dma/bestcomm/fec.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/bestcomm/fec.c`
- Purpose: BestComm helper layer for FEC RX/TX tasks.
- Key symbols/config: `bcom_fec_rx_init/reset()` and `bcom_fec_tx_init/reset()` allocate tasks, load the matching microcode array, fill task var/inc areas, reset BDs, and configure task pragmas/initiators; `self_modified_drd()` scans descriptors backwards to find a DRD location used by TX microcode.
- Dependencies/integration/risk: depends on the core engine APIs and global `bcom_eng`; RX and TX task layouts are distinct and TX explicitly depends on a stable microcode instruction ordering; the main risk is that the DRD self-modification hack is fragile and only documented by code comments.
