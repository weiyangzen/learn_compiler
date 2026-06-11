# Research: sources/bpf-next/drivers/net/ethernet/broadcom/unimac.h

Source group: `group-002419-d3065d177e99`
Grouped report: `Docs/researches/groups/group-002419-d3065d177e99_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/unimac.h`
- Purpose: small register/bitfield header for a UniMAC block, defining control words for MAC enablement, speed selection, pause handling, EEE, frame tags, and FIFO status.
- Key symbols/config: `UMAC_CMD` with `CMD_TX_EN`, `CMD_RX_EN`, `CMD_SPEED_*`, loopback/promisc/padding bits; `UMAC_HD_BKP_CTRL`; `UMAC_EEE_CTRL` and timer/count registers; `UMAC_MAX_FRAME_LEN`, `UMAC_PAUSE_CTRL`, `UMAC_TX_FLUSH`.
- Dependencies/integration: header-only MMIO contract; expected to be consumed by a Broadcom MAC driver that programs these offsets against a mapped UniMAC register block.
- Risks/study notes: offsets are sparse and semantics are entirely bitfield-driven, so the implementation must supply reset ordering and speed/link policy; pay attention to mutually interacting bits like `CMD_TX_RX_EN`, `CMD_AUTO_CONFIG`, and EEE enable/clock-disabling fields.
