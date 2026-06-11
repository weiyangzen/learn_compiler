# Research: sources/bpf-next/net/smc/smc_tx.c

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_tx.c`
- Purpose: SMC transmit path. Producer side copies userspace data into the circular send buffer; consumer side pushes that data via RDMA or ISM and sends CDC updates.
- Important symbols/dependencies: producer logic in `smc_tx_sendmsg()`, `smc_tx_wait()`, `smc_tx_should_cork()`, and autocork helpers; consumer logic in `smc_tx_rdma_writes()`, `smcr_tx_sndbuf_nonempty()`, `smcd_tx_sndbuf_nonempty()`, `smc_tx_pending()`, and `smc_tx_consumer_update()`. It depends heavily on CDC, WR allocation, link state, peer RMBE window tracking, and SMC stats/tracepoints.
- Integration/risk/study notes: concurrency is split across sock lock, `send_lock`, atomics, and delayed work. Window accounting relies on paired barriers around `sndbuf_space` and `peer_rmbe_space`. Urgent-data handling (`urg_tx_pend` / producer flags) is interleaved with corking, so the control path is easy to regress if buffer or CDC sequencing changes.
