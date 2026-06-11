# Research: sources/bpf-next/drivers/usb/host/oxu210hp-hcd.c

Source group: `group-003436-21c665e51a92`
Grouped report: `Docs/researches/groups/group-003436-21c665e51a92_research.md`

## `sources/bpf-next/drivers/usb/host/oxu210hp-hcd.c`
- Purpose: platform USB 2.0 host driver for Oxford OXU210HP, implemented as a quasi-EHCI HCD with chip-top setup plus per-core host logic for two controllers (`OTG` and `SPH`).
- Important symbols/config: `struct oxu_hcd` is the per-controller state; `struct ehci_qtd`/`ehci_qh` mirror EHCI hardware descriptors; fixed on-chip pools are sized by `QHEAD_NUM`, `QTD_NUM`, `BUFFER_NUM`, `MURB_NUM`; module params `log2_irq_thresh`, `park`, and `ignore_oc` tune IRQ latency, async park mode, and overcurrent handling.
- Dependencies: uses Linux USB HCD core, platform driver APIs, MMIO/polling helpers, timers, and EHCI-style scheduling implemented locally instead of reusing generic EHCI code. Top-level chip registers (`OXU_*`) gate clocks/IRQs; `oxu_create()` instantiates two `usb_hcd`s from one platform device.
- Integration role: probe/configure sequence is `oxu_drv_probe()` -> `oxu_init()` -> `oxu_create()` -> `usb_add_hcd()`. Request flow is `oxu_urb_enqueue()` -> QTD/QH build -> async or periodic schedule; root-hub behavior is implemented in `oxu_hub_status_data()`/`oxu_hub_control()`.
- Risks: resource limits are strict and local to on-chip SRAM; bulk URBs above 4096 bytes are split into “micro URBs” and enqueue paths retry with `schedule()`, so pressure can stall callers rather than fail fast; isochronous paths are stubbed with `-ENOSYS`; many hard assertions/`BUG()` paths mean malformed state is fatal.
- Study notes: the most nonstandard parts are the on-chip buffer allocator (`oxu_buf_alloc()`), dummy-QTD queueing trick in `qh_append_tds()`, async unlink/reclaim state machine, and the dual-controller mapping where `is_otg` selects opposite on-chip memory/capability windows.
