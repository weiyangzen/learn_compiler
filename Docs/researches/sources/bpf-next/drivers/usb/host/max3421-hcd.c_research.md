# Research: sources/bpf-next/drivers/usb/host/max3421-hcd.c

Source group: `group-003433-5105d09b5672`
Grouped report: `Docs/researches/groups/group-003433-5105d09b5672_research.md`

## `sources/bpf-next/drivers/usb/host/max3421-hcd.c`
- Purpose: USB host-controller driver for the SPI-attached MAX3421E full-/low-speed host chip, built around a dedicated SPI thread because SPI transfers may sleep.
- Important symbols/config: `struct max3421_hcd`, `struct max3421_ep`, SPI register helpers (`spi_rd8`, `spi_wr8`, `spi_rd_buf`, `spi_wr_buf`), scheduling/transfer functions (`max3421_select_and_start_urb()`, `max3421_next_transfer()`, `max3421_host_transfer_done()`), HCD lifecycle (`max3421_reset/start/stop`), root-hub ops, IRQ handler, SPI worker thread, and DT parser `max3421_of_vbus_en_pin()`. DT property: `maxim,vbus-en-pin`.
- Dependencies: Linux SPI, USB HCD core, kthread API, OF/platform data, MAX3421 register protocol encoded locally, and URB toggle helpers. The root-hub power switch depends on platform-configured GPOUT pin mapping.
- Integration role: translates queued URBs into serial MAX3421 register/FIFO transactions, with all chip IO serialized through `max3421_spi_thread()`. It manages port state, reset/power, retries, toggle synchronization, and a simple two-pass periodic/non-periodic scheduler.
- Risks/study notes: concurrency model is the key design constraint: hard IRQ only wakes/disables IRQ, while real work happens in thread context. Isochronous support is effectively absent because FIFO size is limited to 64 bytes and code only handles single-packet FIFO operations. Error handling differentiates fast retransmit on NAK from slow retry on frame boundaries; follow `curr_urb`, `hien`, and `todo` bits carefully when auditing completion/unlink races.
