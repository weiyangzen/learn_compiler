# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_desc.h

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_desc.h`
- Purpose: descriptor layout definitions and the descriptor-ops interface.
- Important symbols: `struct sxgbe_tx_norm_desc`, `struct sxgbe_rx_norm_desc`, TX/RX context descriptors, checksum insertion enum `tdes_csum_insertion`, and `struct sxgbe_desc_ops`.
- Dependencies: base integer types and `struct sxgbe_extra_stats` forward declaration.
- Integration role: defines the binary in-memory layout that DMA hardware reads/writes, and the abstract API implemented in `sxgbe_desc.c`.
- Risks: hardware ABI depends on these bitfield layouts being exact; comments indicate read-vs-writeback overlays, so misuse of the wrong union view could silently corrupt descriptors.
- Study notes: read alongside `sxgbe_desc.c`; the header explains which fields are read-format versus writeback-format and where context descriptors diverge from normal descriptors.
