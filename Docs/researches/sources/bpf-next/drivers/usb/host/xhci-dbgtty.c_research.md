# Research: sources/bpf-next/drivers/usb/host/xhci-dbgtty.c

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-dbgtty.c`
- Purpose: exposes DbC as a dynamic `ttyDBC*` serial device, with request pools for RX/TX and translation between tty buffers and DbC bulk endpoints.
- Important symbols: `struct dbc_port`, `dbc_start_tx()`, `dbc_start_rx()`, `dbc_read_complete()`, `dbc_write_complete()`, `xhci_dbc_tty_register_device()`/`_unregister_device()`, and `dbc_tty_ops`.
- Dependencies: tty core, tty flip buffer, `idr` minor allocation, `kfifo`, and DbC request APIs from `xhci-dbgcap.c`.
- Integration role: registers a tty device only when DbC reaches configured state, unregisters it on disconnect, and owns the per-port request pools (`read_pool`, `read_queue`, `write_pool`).
- Risks/study notes: RX buffering is split between direct copy and tasklet deferral; `tx_boundary` deliberately preserves tty write boundaries across TRBs and can make later writes return `0` until drained; the driver is globally limited to 64 minors; follow pool/list transitions to understand lifetime.
