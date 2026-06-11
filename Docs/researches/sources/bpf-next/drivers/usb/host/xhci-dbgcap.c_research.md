# Research: sources/bpf-next/drivers/usb/host/xhci-dbgcap.c

Source group: `group-003438-9fed31bf12f6`
Grouped report: `Docs/researches/groups/group-003438-9fed31bf12f6_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-dbgcap.c`
- Purpose: implements xHCI Debug Capability (DbC) controller-side lifecycle, DMA/ring/context setup, request queuing, event polling, sysfs control, and PM suspend/resume.
- Important symbols: `xhci_dbc_mem_init()`/`xhci_dbc_mem_cleanup()`, `dbc_ep_queue()`, `xhci_dbc_do_handle_events()`, `dbc_handle_xfer_event()`, `xhci_alloc_dbc()`/`xhci_dbc_remove()`, and the sysfs attributes (`dbc`, IDs, strings, protocol, poll interval).
- Dependencies: xHCI core ring/context helpers from `xhci.h`, tracepoints, DMA coherent allocations, runtime PM, delayed work, and the TTY-facing `dbc_driver` callbacks provided by `xhci-dbgtty.c`.
- Integration role: this is the hardware-facing DbC engine; it allocates a tiny private xHCI context/ring world, drives the DbC state machine (`DS_DISABLED`..`DS_CONFIGURED`), and notifies the higher-layer driver on configure/disconnect.
- Risks/study notes: bulk transfers assume `count_trbs(...) == 1`; completion paths intentionally drop `dbc->lock`; STALL handling preserves some requests to keep HW/SW TRB sync; sysfs stores are mostly allowed only in `DS_DISABLED`; event handling is polling-based rather than interrupt-driven, so `poll_interval` affects latency and CPU use.
