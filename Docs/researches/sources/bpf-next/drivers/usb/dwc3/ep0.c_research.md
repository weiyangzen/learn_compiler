# Research: sources/bpf-next/drivers/usb/dwc3/ep0.c

Source group: `group-003411-cff54a8bc72e`
Grouped report: `Docs/researches/groups/group-003411-cff54a8bc72e_research.md`

## `sources/bpf-next/drivers/usb/dwc3/ep0.c`
- Purpose: core EP0 state machine for DWC3 gadget mode, covering SETUP parsing, standard request handling, TRB preparation, DATA/STATUS phase transitions, delayed status, stalls, and completion/error paths.
- Key symbols/config: central states/events are `EP0_SETUP_PHASE`, `EP0_DATA_PHASE`, `EP0_STATUS_PHASE`, `dwc->ep0_next_event`, `dwc->three_stage_setup`, `dwc->ep0_expect_in`; TRB helpers `dwc3_ep0_prepare_one_trb()` / `dwc3_ep0_start_trans()`; request path `__dwc3_gadget_ep0_queue()` and delegate hook `dwc3_ep0_delegate_req()`.
- Dependencies/integration: interacts heavily with gadget core structures (`usb_request`, `usb_ctrlrequest`, `usb_gadget_set_state`), DWC3 command helpers (`dwc3_send_gadget_ep_cmd`, `dwc3_send_gadget_generic_command`), endpoint halt/transfer-stop helpers, and the gadget driver’s `setup()` callback.
- Risks/study notes: control-transfer handling is full of hardware-specific workarounds, especially immediate DATA-phase start, bounce TRBs for unaligned OUT and zero-length cases, and `SETUP_PENDING` completion semantics; several paths intentionally unlock and call gadget driver callbacks (`async_callbacks`), so concurrency and state transitions around delayed status, back-to-back SETUPs, and ENDTRANSFER completion are the main study hotspots.
