# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_usb_ops.c

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_91x_usb_ops.c`
- Purpose: USB RX worker thread.
- Important symbols/config: single entry point `rsi_usb_rx_thread()`.
- Integration role: drains `dev->rx_q`, calls `rsi_read_pkt(common, skb->data, 0)` for each completed URB payload, frees SKBs, and terminates cleanly on `thread_done`.
- Dependencies: USB completion path in `rsi_91x_usb.c` enqueues SKBs and signals `rx_thread.event`; packet parsing is delegated to common code.
- Risks: on a parse error it breaks out of the inner loop and leaves any later queued SKBs for the next wakeup; recovery relies on future events. There is no per-packet isolation beyond logging and queue purge at thread exit.
- Study notes: tiny file, but it confirms that USB and SDIO share the same higher-level frame format and parser.
