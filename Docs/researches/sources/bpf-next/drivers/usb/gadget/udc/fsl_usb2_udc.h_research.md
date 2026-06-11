# Research: sources/bpf-next/drivers/usb/gadget/udc/fsl_usb2_udc.h

Source group: `group-003425-475682b3b8e9`
Grouped report: `Docs/researches/groups/group-003425-475682b3b8e9_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/fsl_usb2_udc.h`
- Purpose: hardware/software contract for the Freescale UDC. It defines MMIO register maps, queue-head and transfer-descriptor layouts, endpoint/request/controller private structs, and the bitfield macros used throughout `fsl_udc_core.c`.
- Important symbols/configuration: `struct usb_dr_device`, `struct usb_sys_interface`, `struct ep_queue_head`, `struct ep_td_struct`, and private runtime objects `struct fsl_req`, `struct fsl_ep`, `struct fsl_udc`. Most driver logic depends on the many `USB_*`, `PORTSCX_*`, `EPCTRL_*`, `DTD_*`, and `EP_QUEUE_HEAD_*` macros here.
- ABI/binary-tooling relevance: the queue-head and dTD layouts are controller-facing DMA structures; alignment constants `DTD_ALIGNMENT`, `QH_ALIGNMENT`, and `UDC_DMA_BOUNDARY` are part of the hardware contract. Comments explicitly note little-endian expectations for QH/dTD contents.
- Integration role: utility macros like `ep_index()`, `ep_is_in()`, `get_ep_by_pipe()`, `get_pipe_by_windex()`, and `get_qh_by_ep()` encode the driver’s endpoint numbering model, especially the special handling where one software ep0 represents both directions.
- Dependencies: includes only USB core headers directly, but `struct fsl_udc` embeds `struct fsl_usb2_platform_data *pdata`, so the C file must pair this header with Freescale platform definitions.
- Risks/study notes: `ep_index()` and `ep_is_in()` depend on `ep.desc` or ep0 side state, so call sites must already have valid endpoint state; `get_ep_by_pipe()` is intentionally non-linear for ep0 and is easy to misuse; several register arrays are fixed-size in the struct (`endptctrl[6]`), so endpoint-count assumptions come from hardware conventions rather than dynamic bounds in this header.
