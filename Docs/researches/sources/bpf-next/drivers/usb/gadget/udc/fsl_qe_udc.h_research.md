# Research: sources/bpf-next/drivers/usb/gadget/udc/fsl_qe_udc.h

Source group: `group-003424-2f4d927ac952`
Grouped report: `Docs/researches/groups/group-003424-2f4d927ac952_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/fsl_qe_udc.h`
- Purpose: internal definitions for the Freescale QE/CPM UDC driver, including register/parameter RAM layouts, BD bitfields, endpoint/frame/request/device structs, and controller constants.
- Important symbols: hardware limits like `USB_MAX_ENDPOINTS`, `USB_BDRING_LEN_RX`, `MIN_EMPTY_BDS`; register masks such as `USB_E_*`, `USB_THS_*`, `USB_RHS_*`; parameter RAM structs `usb_device_para` and `usb_ep_para`; EP0 states `WAIT_FOR_SETUP`..`DATA_STATE_RECV`; frame metadata `struct qe_frame` with `PID_*`, `ZLP`, `FRAME_ERROR`; runtime structs `qe_req`, `qe_ep`, `qe_udc`; BD bits `T_*` and `R_*`.
- Dependencies: gadget core types plus Freescale/QE-specific types like `struct qe_bd` and `struct usb_ctlr`, which are provided by headers included by the `.c` file.
- Integration role: single source of truth for the QE driver’s internal ABI. The implementation in `fsl_qe_udc.c` uses these macros to interpret controller state, schedule DMA buffers, and manage control/data phases.
- Risks: many macros assume initialized endpoint descriptors, especially `ep_index()` and `ep_is_in()`. Ring sizes are large and policy-heavy (`USB_BDRING_LEN_RX = 256`, `MIN_EMPTY_BDS = 128`), so memory pressure and flow-control behavior are baked into the header. The design exposes a lot of mutable state in `qe_ep`/`qe_udc`, so correctness depends on strict lock discipline in the implementation.
- Study notes: read this header before the `.c` file. The driver logic is much easier to follow once the frame bits, EP0 states, and BD status fields are familiar.
