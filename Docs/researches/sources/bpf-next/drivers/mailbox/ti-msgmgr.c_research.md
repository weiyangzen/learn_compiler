# Research: sources/bpf-next/drivers/mailbox/ti-msgmgr.c

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mailbox/ti-msgmgr.c`
- TI Message Manager / Secure Proxy mailbox controller. It models SoC integration with `struct ti_msgmgr_desc`, allocates one `ti_queue_inst` per valid queue/thread, exposes them through the mailbox framework, and supports both interrupt-driven RX and suspend-time polled RX.
- Key symbols: `ti_msgmgr_queue_rx_data()` does strict 32-bit MMIO reads of full message slots; `ti_msgmgr_send_data()` writes payload, zero-fills remaining registers for compatibility, and optionally polls a response queue; `ti_msgmgr_of_xlate()` uses either `(queue_id, proxy_id)` or just `proxy_id` for secure proxy instances.
- Risks/study notes: `ti_msgmgr_send_data()` returns `false` on queue error, which is effectively success in an `int` API; `ti_msgmgr_queue_setup()` checks `queue_id > d->queue_count`, so an equal-to-count queue ID would slip through; PM suspend/resume flips RX queues into polled mode because TI-SCI traffic may continue during late/noirq phases.
