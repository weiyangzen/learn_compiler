# Research: sources/bpf-next/net/smc/smc_rx.c

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/smc/smc_rx.c`
- Purpose: SMC receive-side data path from RMBE to userspace or splice pipe. It wakes readers, copies or splices ring-buffer data, updates consumer cursors, and handles urgent data semantics.
- Important symbols/dependencies: `smc_rx_recvmsg()`, `smc_rx_wait()`, `smc_rx_update_consumer()`, `smc_rx_splice()`, and the pipe ops `smc_pipe_ops`. It depends on cursor helpers, CDC state (`local_tx_ctrl.cons`, urgent state), `smc_tx_consumer_update()`, and socket wakeup/poll infrastructure.
- Integration/risk/study notes: the code mixes ring-buffer wrap handling, `MSG_PEEK`, urgent-byte skipping, and splice lifetime accounting (`splice_pending`). Correctness relies on atomic counters plus memory barriers around `bytes_to_rcv`; splice release updates the consumer later, so reads are intentionally blocked while `splice_pending` is non-zero.
