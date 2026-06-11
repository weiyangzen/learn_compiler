# Research: sources/bpf-next/drivers/dma/bestcomm/gen_bd.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/bestcomm/gen_bd.c`
- Purpose: Generic BestComm FIFO/BD task support plus PSC-specific wrappers.
- Key symbols/config: `bcom_gen_bd_rx_init/reset()` and `_tx_init/reset()` parallel the FEC helpers but parameterize initiator/IPR/fifo; `bcom_psc_params[]` maps PSC indices to initiator/IPR constants; `bcom_psc_gen_bd_rx_init()` and `_tx_init()` are convenience frontends.
- Dependencies/integration/risk: integrates BestComm with PSC peripherals without embedding PSC logic into the core engine; study notes are the caller-provided initiator model and the PSC lookup table; visible risk is the stray `struct psc;` no-op inside `bcom_psc_gen_bd_tx_init()`, which looks harmless but suspicious.
