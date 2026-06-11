# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_txrx.h

Source group: `group-002612-ae69d9cceeb1`
Grouped report: `Docs/researches/groups/group-002612-ae69d9cceeb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_txrx.h`
- Purpose: declares the externally used Tx/Rx datapath entrypoints for the Ionic driver.
- Important symbols: `ionic_rx_fill`, `ionic_rx_empty`, `ionic_tx_empty`, NAPI handlers, `ionic_start_xmit`, `ionic_rx_service`, `ionic_xdp_xmit`, and `ionic_tx_flush`.
- Dependencies: forward declaration of `struct bpf_prog`; concrete queue/CQ/netdev types come from other driver/kernel headers.
- Integration role: boundary between datapath implementation and the rest of the driver; callers only need this header to hook NAPI and ndo/xdp operations.
- Risks: small surface area means callers must already respect queue/CQ lifecycle assumptions established elsewhere; no comments here document locking or context requirements.
- Study notes: the presence of both `ionic_rx_service` and NAPI handlers shows some call sites want single-completion service while others want poll-loop orchestration.
