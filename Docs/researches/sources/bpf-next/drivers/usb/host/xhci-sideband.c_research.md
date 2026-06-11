# Research: sources/bpf-next/drivers/usb/host/xhci-sideband.c

Source group: `group-003440-11ca9da712e3`
Grouped report: `Docs/researches/groups/group-003440-11ca9da712e3_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-sideband.c`
Purpose: implements xHCI “sideband” support so an auxiliary client driver can access endpoint transfer rings and optionally a dedicated secondary interrupter/event ring for one USB device attached to an xHCI controller.

- Important symbols: `xhci_sideband_register()` allocates/binds one `struct xhci_sideband` to `xhci->devs[udev->slot_id]`; `xhci_sideband_unregister()` tears it down, removing all tracked endpoints and any secondary interrupter. Endpoint lifecycle is managed by `xhci_sideband_add_endpoint()`, `xhci_sideband_remove_endpoint()`, and `xhci_sideband_stop_endpoint()`.
- Buffer export path: `xhci_ring_to_sgtable()` converts an xHCI ring’s segments into an `sg_table`, using `dma_get_sgtable()` per segment and `sg_alloc_table_from_pages()` to build page links; it also stores the first segment DMA address in `sg_dma_address(sgt->sgl)` so the client can learn the ring IOVA.
- Interrupter support: `xhci_sideband_create_interrupter()`, `xhci_sideband_remove_interrupter()`, `xhci_sideband_get_event_buffer()`, and `xhci_sideband_interrupter_id()` wrap secondary interrupter allocation/removal and expose its event ring plus target ID for TRB programming.
- Dependencies/integration: depends on internal xHCI types and helpers from `xhci.h` (`xhci_stop_endpoint_sync`, `xhci_create_secondary_interrupter`, `xhci_remove_secondary_interrupter`, endpoint/ring structures) and public sideband ABI from `<linux/usb/xhci-sideband.h>`. `xhci_sideband_check()` integrates with USB offload PM state via `usb_offload_check()`.
- Concurrency: `sb->mutex` serializes endpoint/interrupter mutations; registration/unregistration also touches `xhci->lock` when binding `vdev->sideband`. Internal remove helpers assert the mutex. Notification callback `xhci_sideband_notify_ep_ring_free()` is synchronous by contract.
- Risks/study notes: `xhci_ring_to_sgtable()` allocates `pages` but only frees it on error, not on success, so the caller-visible contract (“Caller needs to free the returned sg_table”) does not mention that internal array lifetime; this is worth checking against current kernel helper semantics. DMA-mask compatibility is explicitly unresolved in comments: the sideband client may be unable to DMA to xHCI-allocated rings if its mask is smaller. Sideband type support is intentionally restricted to `XHCI_SIDEBAND_VENDOR`.
