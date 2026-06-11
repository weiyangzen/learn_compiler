# Research: sources/bpf-next/drivers/net/ethernet/faraday/ftmac100.h

Source group: `group-002449-d47895d9322a`
Grouped report: `Docs/researches/groups/group-002449-d47895d9322a_research.md`

## `sources/bpf-next/drivers/net/ethernet/faraday/ftmac100.h`
Purpose: hardware contract header for FTMAC100 register offsets, bitfields, and DMA descriptor layouts. Important symbols: `FTMAC100_OFFSET_*`, `FTMAC100_MACCR_*`, `FTMAC100_PHYCR_*`, and descriptor structs `ftmac100_txdes` / `ftmac100_rxdes` aligned to 16 bytes with software-only `txdes3`/`rxdes3` side channels. Dependencies/integration: consumed directly by `ftmac100.c`; descriptor bit encodings constrain buffer sizes to 11 bits (`0x7ff`) and ring end markers (`EDOTR`, `EDORR`). Risks: descriptor software-private fields are `unsigned int`, not pointer-sized; header exposes many unused register definitions, so only a subset is validated in this prompt. Study notes: RX/TX ownership is DMA-high-bit based, RX length is `RFL`, and the MACCR/interrupt masks explain most policy choices seen in the C file.
