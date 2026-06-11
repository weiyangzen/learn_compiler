# Research: sources/bpf-next/net/smc/smc_cdc.c

Source group: `group-004140-985e3e2243ae`
Grouped report: `Docs/researches/groups/group-004140-985e3e2243ae_research.md`

## `sources/bpf-next/net/smc/smc_cdc.c`
- Purpose: implements CDC (Connection Data Control) message send/receive handling, which is the flow-control and close-signal channel for established SMC connections.
- Important symbols/configuration:
  - TX completion path: `smc_cdc_tx_handler()`.
  - Send path: `smc_cdc_get_free_slot()`, `smc_cdc_msg_send()`, `smc_cdc_get_slot_and_msg_send()`, `smcr_cdc_msg_send_validation()`, `smcd_cdc_msg_send()`.
  - RX path: `smc_cdc_msg_recv_action()`, `smc_cdc_msg_validate()`, `smc_cdc_rx_handler()`, `smcd_cdc_rx_tsklet()`, `smcd_cdc_rx_init()`.
  - Registration: `smc_cdc_rx_handlers[]`, `smc_cdc_init()`.
- Dependencies:
  - RDMA write queue APIs via `smc_wr.*`.
  - TX/RX/close hooks from `smc_tx.h`, `smc_rx.h`, `smc_close.h`, `smc_ism.h`.
  - Uses `struct smc_connection` fields defined in `smc.h` and conversions from `smc_cdc.h`.
- Integration role:
  - For SMC-R, CDC messages are explicit RDMA/WR traffic with pending-slot accounting.
  - For SMC-D, CDC state is written into shared DMB memory and consumed via tasklet-triggered reads.
  - RX updates drive buffer-space accounting, urgent-data signaling, wakeups, and passive-close scheduling.
- Risks:
  - Correct cursor math is critical; free-space and unread-byte counts are advanced from CDC deltas.
  - Multiple memory barriers guard atomic counters such as `sndbuf_space`, `peer_rmbe_space`, `bytes_to_rcv`, and `cdc_pend_tx_wr`.
  - Failover validation and out-of-sync detection can force abort work; this path is easy to mishandle.
- Study notes:
  - Separate SMC-R and SMC-D mentally: same logical CDC semantics, different transport/write mechanics.
  - `smc_cdc_msg_recv_action()` is the main “state advance” function for data, urgent handling, backpressure release, and close detection.
