# Research: sources/bpf-next/drivers/usb/dwc2/hcd_intr.c

Source group: `group-003409-85fd72afa573`
Grouped report: `Docs/researches/groups/group-003409-85fd72afa573_research.md`

## `sources/bpf-next/drivers/usb/dwc2/hcd_intr.c`
- Purpose: host-mode interrupt engine for DWC2 HCD. It clears global/channel interrupts, advances schedules on SOF, decodes host channel outcomes, updates URB/QTD/QH state, and releases or requeues channels.
- Important symbols: `dwc2_handle_hcd_intr()` is the top-level dispatcher for `GINTSTS` bits; `dwc2_hc_intr()` and `dwc2_hc_n_intr()` fan into per-channel handlers; `dwc2_hc_xfercomp_intr()`, `dwc2_hc_stall_intr()`, `dwc2_hc_nak_intr()`, `dwc2_hc_nyet_intr()`, `dwc2_hc_xacterr_intr()`, `dwc2_hc_ahberr_intr()` encode the transfer outcome matrix. `dwc2_get_actual_xfer_length()`, `dwc2_update_urb_state()`, and `dwc2_update_isoc_urb_state()` are the core accounting helpers.
- Configuration-sensitive behavior: many paths branch on `hsotg->params.host_dma`, `dma_desc_enable`, `dma_desc_fs_enable`, `uframe_sched`, and `host_support_fs_ls_low_power`; debug-only behavior depends on `DEBUG`, `DEBUG_SOF`, and `CONFIG_USB_DWC2_TRACK_MISSED_SOFS`. `DWC2_NAKS_BEFORE_DELAY` ties into queue-side backoff.
- Dependencies: uses register/mask definitions from `hw.h` via `core.h`; relies heavily on HCD helpers from `hcd.h` (`dwc2_hcd_queue_transactions`, `dwc2_host_complete`, `dwc2_hcd_qh_deactivate`, `dwc2_hc_cleanup`, `dwc2_hc_halt`, descriptor-DMA completion helpers). Also integrates with USB core TT cleanup through `usb_hub_clear_tt_buffer()`.
- Integration role: this is the runtime state machine joining hardware completion semantics to queue management in `hcd_queue.c`. It turns HCINT/HPRT0/GINTSTS events into list moves across periodic/non-periodic schedules and into URB completion callbacks.
- Risks: interrupt ordering is delicate. `dwc2_check_qtd_still_ok()` exists because handlers may free/unlink the active QTD mid-dispatch. DMA vs slave mode semantics diverge sharply, split transactions have many special cases, and there are explicit hardware-workaround branches for descriptor DMA and split ISO. Length trimming guards against hardware/accounting mismatches.
- Study notes: trace `dwc2_handle_hcd_intr()` -> `dwc2_hc_intr()` -> one of the channel handlers, then follow `dwc2_halt_channel()` / `dwc2_release_channel()` into queue reactivation. The SOF path plus `dwc2_pick_first_frame()` in `hcd_queue.c` explains periodic execution timing.
