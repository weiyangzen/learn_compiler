# Research: sources/bpf-next/drivers/usb/cdns3/cdns3-ep0.c

Source group: `group-003398-bd6298b1a645`
Grouped report: `Docs/researches/groups/group-003398-bd6298b1a645_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdns3-ep0.c`
- Purpose: endpoint-0 control path for gadget mode, covering setup decoding, standard request handling, status/data stage management, and EP0 request queuing.
- Important symbols:
  - `cdns3_ep0_run_transfer()`: programs up to two TRBs for EP0, including optional ZLP and optional `ERDY`.
  - `cdns3_ep0_delegate_req()`: temporarily drops `priv_dev->lock` and forwards setup requests to the gadget driver’s `->setup()`.
  - Standard request handlers: `cdns3_req_ep0_set_address`, `_set_configuration`, `_get_status`, `_handle_feature`, `_set_sel`, `_set_isoch_delay`.
  - `cdns3_ep0_setup_phase()` drives SETUP -> DATA/STATUS progression and handles delayed status.
  - `cdns3_check_ep0_interrupt_proceed()` is the EP0 IRQ-side state machine.
- Dependencies:
  - Uses register definitions and types from `cdns3-gadget.h`.
  - Calls many helpers from `cdns3-gadget.c`: `cdns3_select_ep`, `cdns3_next_request`, `cdns3_gadget_giveback`, `cdns3_ep_config`, `cdns3_set_hw_configuration`, halt helpers, wakeup helper.
  - Integrates with composite/gadget core APIs and workqueues (`pending_status_wq`).
- Integration role:
  - Owns default control endpoint semantics before non-control endpoints are configured.
  - Bridges hardware events (`SETUP`, `IOC`, `DESCMIS`) to gadget-driver callbacks and request completion.
  - Special-cases deferred `SET_CONFIGURATION`: software completion is queued because the hardware does not interrupt for EP0 status stage.
- Risks:
  - `cdns3_gadget_ep0_set_halt()` is a stub returning `0`; EP0 halt semantics are not implemented here.
  - Delayed-status and `pending_status_request` handling is subtle; correctness depends on `status_completion_no_call` and workqueue timing.
  - Setup processing unlocks around gadget callbacks; readers should watch shared fields like `setup_pending`, `ep0_stage`, `wait_for_setup`.
- Study notes:
  - Follow `cdns3_ep0_setup_phase()` first; it is the clearest map of standard vs delegated control flow.
  - `priv_dev->ep0_stage` is the key software state variable: `CDNS3_SETUP_STAGE`, `DATA_STAGE`, `STATUS_STAGE`.
