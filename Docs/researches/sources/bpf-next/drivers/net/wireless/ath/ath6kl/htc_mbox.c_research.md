# Research: sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc_mbox.c

Source group: `group-002750-4ed49cbbe3e3`
Grouped report: `Docs/researches/groups/group-002750-4ed49cbbe3e3_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath6kl/htc_mbox.c`
- Purpose: mailbox-mode HTC implementation, including target handshake, service connection, credit-based TX scheduling, send/receive bundling, trailer parsing, control-buffer management, and stop/reset/cleanup logic.
- Important symbols/configuration: credit algorithms (`ath6kl_credit_*`), bundling thresholds and setup (`htc_setup_msg_bndl`, `ath6kl_htc_tx_bundle`, `ath6kl_htc_rx_bundle`), control-message flow (`htc_wait_for_ctrl_msg`, `htc_setup_tx_complete`, `ath6kl_htc_mbox_conn_service`), and RX pending handler `ath6kl_htc_rxmsg_pending_handler`.
- Dependencies: sits on top of HIF mailbox/scatter primitives from `hif.h`/`hif-ops.h`, uses `core.h` for sizes and endpoint mapping, and emits trace/debug events.
- Integration role: this is the full HTC engine for mailbox transports. It owns the endpoint queues, credit accounting, interrupt-driven RX fetch path, and synchronous startup handshake used before normal traffic begins.
- ABI/protocol-relevant details: consumes and produces the packed HTC wire messages from `htc.h`; trailer parsing handles credit reports and lookahead records; TX prep writes HTC headers in-place and may realign payload buffers before DMA.
- Risks: heavy pointer arithmetic and in-place header prepend/remove logic; multiple lock domains (`htc_lock`, `rx_lock`, `tx_lock`) protect overlapping lifecycles; credit redistribution policy is subtle and priority-sensitive; RX bundle/lookahead logic is correctness-critical.
- Study notes: read in this order: `ath6kl_htc_mbox_wait_target()`, `ath6kl_htc_mbox_conn_service()`, TX queueing (`ath6kl_htc_tx_from_queue()`), RX path (`ath6kl_htc_rxmsg_pending_handler()`), then stop/reset. This file is the highest-value target for understanding ath6kl data movement.
