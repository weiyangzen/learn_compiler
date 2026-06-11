# Research: sources/bpf-next/include/linux/fsl/bestcomm/ata.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/bestcomm/ata.h`
Purpose: task-specific BestComm ATA DMA interface.
Key symbols/config: `struct bcom_ata_bd` and task lifecycle helpers `bcom_ata_init`, `*_prepare`, `reset_bd`, `release`.
Dependencies/integration: thin specialization layer over generic BestComm task infrastructure.
Risks/study notes: no status-bit definitions here, so interpretation lives elsewhere. This header is pure contract, not policy.
