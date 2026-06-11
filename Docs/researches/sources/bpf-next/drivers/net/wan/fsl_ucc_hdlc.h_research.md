# Research: sources/bpf-next/drivers/net/wan/fsl_ucc_hdlc.h

Source group: `group-002717-e87ea6daf982`
Grouped report: `Docs/researches/groups/group-002717-e87ea6daf982_research.md`

## `sources/bpf-next/drivers/net/wan/fsl_ucc_hdlc.h`
- Purpose: QE UCC HDLC private header defining register/BD/driver-private layout and constants used by `fsl_ucc_hdlc.c`.
- Important symbols/config: `struct ucc_hdlc_param` (QE protocol parameter RAM), `struct ucc_hdlc_private`, ring sizes (`TX_BD_RING_LEN`, `RX_BD_RING_LEN`), buffer sizes, HDLC header/CRC constants, CRC presets, and queue-state fields for suspend/resume.
- Dependencies: QE IMMR/QE/UCC/UCC-fast headers and netdevice/skbuff types.
- Integration role: captures the ABI between the driver C file and the QE hardware programming model, especially PRAM layout and in-memory queue bookkeeping.
- Risks: many constants are hard-coded for one queue geometry and one receive buffer size; changing them affects PRAM programming, DMA memory sizing, and BD arithmetic together.
- Study notes: read this header alongside `uhdlc_init()` and the PM code; it explains what state must persist across init/open/suspend/resume.
