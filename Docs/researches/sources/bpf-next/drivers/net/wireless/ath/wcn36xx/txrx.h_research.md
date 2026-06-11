# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/txrx.h

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/txrx.h`
- Purpose: defines RX/TX buffer descriptor and PDU bitfield layouts plus TX/RX helper prototypes.
- Important symbols/config: queue/rate constants (`WCN36XX_TX_B_WQ_ID`, `WCN36XX_BD_RATE_*`), `enum wcn36xx_txbd_ssn_type`, `struct wcn36xx_pdu`, `struct wcn36xx_rx_bd`, `struct wcn36xx_tx_bd`.
- Dependencies/integration: shared between transport/data-path code and whatever submits/parses hardware/DXE buffers; depends on `wcn36xx.h` and HAL stats types.
- Risks/study notes: these bitfield structs are hardware ABI definitions, so packing/endian assumptions are critical; the codebase relies on explicit 32-bit byte-order conversion around them rather than per-field helpers.
