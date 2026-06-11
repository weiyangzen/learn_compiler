# Research: sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-ep0.c

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/cdns2/cdns2-ep0.c`
- Purpose: dedicated ep0/control-transfer engine for the Cadence USBHS gadget driver.
- Important symbols: setup parsing `cdns2_handle_setup_packet`; ep0 DMA enqueue `cdns2_ep0_enqueue`; control-request helpers for `SET_ADDRESS`, `SET_CONFIGURATION`, `GET_STATUS`, `SET/CLEAR_FEATURE`; stage helpers `cdns2_ep0_stall`, `cdns2_status_stage`, `cdns2_transfer_completed`; ep0 ops `cdns2_gadget_ep0_*`.
- Dependencies: gadget core, composite helpers, Cadence device/endpoint abstractions, trace hooks.
- Integration role: handles SETUP packets directly from controller registers, delegates unsupported requests to the bound gadget driver, tracks `pdev->ep0_stage`, and synthesizes software completion for status stages that lack hardware completion interrupts.
- Risks: stage handling depends on `cdns2_check_new_setup()` to detect overwritten SETUP packets; status-stage completion for `SET_CONFIGURATION` is special-cased via workqueue callback; endpoint index mapping from `wIndex` is controller-specific.
- Study notes: this file cleanly isolates ep0 from the general TRB data path. The subtle bit is that controller auto-acks some control behavior, so software sometimes only tracks state, not the packet itself.
