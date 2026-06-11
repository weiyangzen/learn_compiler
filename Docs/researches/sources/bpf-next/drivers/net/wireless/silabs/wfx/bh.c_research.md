# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/bh.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bh.c`
- Purpose: bottom-half engine that arbitrates firmware RX indications and TX submissions. It wakes/releases the chip, drains RX messages, sends pending HIF traffic, and acks SDIO reads.
- Important symbols: `device_wakeup()`, `rx_helper()`, `bh_work_rx()`, `tx_helper()`, `bh_work_tx()`, `bh_work()`, `wfx_bh_request_rx()/tx()/poll_irq()`. Depends on bus I/O (`hwio.h`), HIF parsing (`hif_rx.h`, `hif_api_cmd.h`), GPIO wakeup, and queue logic.
- Integration/risk/study notes: this is central concurrency code tying IRQs, completions, firmware buffer accounting, and workqueues together. Risks include sequence-number drift, mismatched `tx_buffers_used`, piggyback/control-register races, and special handling for old firmware wakeup bugs. Study with `bh.h`, `queue.c`, `hif_rx.c`, and bus implementations.
