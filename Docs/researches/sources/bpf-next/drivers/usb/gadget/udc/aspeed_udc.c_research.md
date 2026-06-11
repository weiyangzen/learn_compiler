# Research: sources/bpf-next/drivers/usb/gadget/udc/aspeed_udc.c

Source group: `group-003422-4f506cbf6f7c`
Grouped report: `Docs/researches/groups/group-003422-4f506cbf6f7c_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed_udc.c`
- Purpose: standalone Aspeed AST2600 USB device-controller driver, separate from the virtual-hub driver; provides one EP0 plus four programmable endpoints with optional descriptor-mode DMA.
- Important symbols: `struct ast_udc_dev`, `struct ast_udc_ep`, `struct ast_udc_request`; queue/completion helpers `ast_udc_done()`, `ast_udc_nuke()`, `ast_udc_epn_kick[_desc]()`; EP0 setup/data handlers; `ast_udc_isr()` and platform probe/remove paths.
- Configuration: hard-coded endpoint count and descriptor mode defaults (`AST_UDC_NUM_ENDPOINTS`, `AST_UDC_DESCS_COUNT`, `AST_UDC_DESC_MODE`); `force_usb1` is detected from `usb_get_maximum_speed()` but visible code does not program an FS-only control bit from it.
- Dependencies: Linux gadget framework, DMA mapping, platform clocks/IRQs, and direct MMIO register programming through the local register macros. The driver is largely self-contained and does not share the vHub header.
- Integration role: exposes a gadget UDC to gadget drivers via `usb_add_gadget_udc()`, handling bus reset/suspend/resume, endpoint request flow, and remote wakeup for a single-function device controller.
- Risks: `ast_udc_ep_queue()` adds the request to the endpoint queue before `usb_gadget_map_request()` and does not remove it on map failure; `ast_udc_ep_dequeue()` uses `req` after the loop without guaranteed initialization if the queue is empty; `ast_udc_ep_set_halt()` reads `AST_UDC_EP_CONFIG` from the controller base instead of the endpoint register block for non-EP0; `ast_udc_remove()` explicitly documents broken behavior if a gadget driver is still bound.
