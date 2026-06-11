# Research: sources/bpf-next/include/linux/fsl/bestcomm/fec.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/bestcomm/fec.h`
Purpose: BestComm task interface for MPC52xx FEC Ethernet RX/TX.
Key symbols/config: `struct bcom_fec_bd`, TX/RX status bit definitions including `BCOM_FEC_RX_BD_ERRORS`, and init/reset/release entry points for RX and TX tasks.
Dependencies/integration: specialized layer on top of generic BestComm queueing, targeting FEC FIFOs.
Risks/study notes: RX status packs both frame-length and error bits; consumers must mask carefully. Separate task init/reset paths imply distinct DMA programs for TX vs RX.
