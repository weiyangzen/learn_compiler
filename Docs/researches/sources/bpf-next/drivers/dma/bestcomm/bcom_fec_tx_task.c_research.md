# Research: sources/bpf-next/drivers/dma/bestcomm/bcom_fec_tx_task.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/bestcomm/bcom_fec_tx_task.c`
- Purpose: Embedded BestComm microcode for FEC transmit.
- Key symbols/config: larger descriptor image than RX, with trailing `VAR[13]-VAR[19]` and `INC[0]-INC[6]`; comments reveal self-modifying or EU-assisted behavior.
- Dependencies/integration/risk: paired with `self_modified_drd()` and `bcom_fec_tx_reset()` in `fec.c`; study the “2nd to last DRD” hack there, because TX setup depends on this binary layout not changing.
