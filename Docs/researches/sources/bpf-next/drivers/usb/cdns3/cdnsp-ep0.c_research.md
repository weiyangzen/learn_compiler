# Research: sources/bpf-next/drivers/usb/cdns3/cdnsp-ep0.c

Source group: `group-003399-aed1088a57a0`
Grouped report: `Docs/researches/groups/group-003399-aed1088a57a0_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-ep0.c`
- Purpose: control-endpoint state machine for standard and delegated setup requests. It drives EP0 stall/status handling, standard request dispatch, and setup-stage bookkeeping.
- Important symbols/config: `cdnsp_ep0_stall()`, `cdnsp_ep0_delegate_req()`, `cdnsp_ep0_set_config()`, `cdnsp_ep0_set_address()`, `cdnsp_status_stage()`, `cdnsp_ep0_handle_status()`, `cdnsp_ep0_handle_feature_*()`, `cdnsp_ep0_set_sel()`, `cdnsp_setup_analyze()`. State fields used heavily: `ep0_stage`, `three_stage_setup`, `ep0_expect_in`, `test_mode`, `may_wakeup`, `u1_allowed`, `u2_allowed`.
- Dependencies: USB chapter-9 request constants, gadget core state (`usb_gadget_set_state()`), controller helpers such as `cdnsp_halt_endpoint()`, `cdnsp_setup_device()`, `cdnsp_reset_device()`, `cdnsp_ep_enqueue()`, and trace hooks from `cdnsp-trace.h`.
- Integration role: called from ring/event handling when a setup TRB arrives. Standard requests are handled locally; class/vendor/interface-specific requests are delegated to `gadget_driver->setup()` with the device spinlock dropped.
- Risks: lock drop/reacquire around `gadget_driver->setup()` means state can change mid-request. Endpoint lookup from `wIndex` assumes valid addressing. Feature handling mixes boolean flags and `may_wakeup` as a counter for interface suspend semantics. Stall behavior differs between two-stage and three-stage setup, so EP0 bugs can be subtle.
- Study notes: start from `cdnsp_setup_analyze()`. It resets EP0 software/hardware state, clears stale pending requests, derives transfer direction from `wLength`/`USB_DIR_IN`, then routes into `cdnsp_ep0_std_request()` or driver delegation.
