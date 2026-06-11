# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/bh.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/bh.c`
- Implements the CW1200 “bottom half” worker: IRQ wakeup, message queue servicing, RX/TX pumping, power-save wake/sleep transitions, and suspend/resume coordination.
- Key entry points are `cw1200_register_bh()`, `cw1200_unregister_bh()`, `cw1200_irq_handler()`, `cw1200_bh_wakeup()`, `cw1200_bh_suspend()`, and `cw1200_bh_resume()`. Internally, `cw1200_bh()` is the long-running worker loop.
- RX/TX helpers are transport-neutral: `cw1200_bh_rx_helper()` reads queue-mode frames via `cw1200_data_read()`, parses `struct wsm_hdr`, handles special indications and TX-buffer release, then hands frames to `wsm_handle_rx()`. `cw1200_bh_tx_helper()` gets packets from `wsm_get_tx()`, fills sequence numbers, aligns length with `hwbus_ops->align_size()`, and writes via `cw1200_data_write()`.
- Depends on `hwio.h`, `wsm.h`, `hwbus.h`, `debug.h`, `fwio.h`, and the shared state in `struct cw1200_common`; it is the bridge between bus-level interrupts and higher WSM/mac80211 processing.
- Integration role: this is the driver’s central runtime scheduler for firmware I/O and queue-mode flow control.
- Risks/study notes: `rx_resync` in `cw1200_bh_rx_helper()` is local, so sequence resync state does not persist across calls. In the TX path, `pending_tx = tx` happens after `tx` was cleared, so the “retry later” path is easy to misread and worth checking against intended behavior.
