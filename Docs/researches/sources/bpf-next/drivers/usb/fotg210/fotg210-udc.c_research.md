# Research: sources/bpf-next/drivers/usb/fotg210/fotg210-udc.c

Source group: `group-003413-625e614ba5b2`
Grouped report: `Docs/researches/groups/group-003413-625e614ba5b2_research.md`

## `sources/bpf-next/drivers/usb/fotg210/fotg210-udc.c`

- Purpose: device-side USB gadget controller driver. It handles endpoint enable/disable, request queueing, control endpoint setup processing, DMA-based FIFO transfers, IRQ dispatch, gadget registration, PHY/VBUS hooks, and probe/remove.
- Important symbols/configuration:
  - Endpoint ops: `fotg210_ep_ops`; gadget ops: `fotg210_gadget_ops`.
  - Control-path handlers: `fotg210_setup_packet()`, `fotg210_get_status()`, `fotg210_set_address()`, `fotg210_set_feature()`, `fotg210_clear_feature()`.
  - DMA path: `fotg210_start_dma()` -> `fotg210_enable_dma()` -> `fotg210_wait_dma_done()` -> `fotg210_disable_dma()`.
  - IRQ groups split into group 0 control, group 1 FIFO, group 2 bus/DMA events in `fotg210_irq()`.
- Dependencies/integration:
  - Uses shared controller wrapper from [`fotg210.h`](sources/bpf-next/drivers/usb/fotg210/fotg210.h) and device-register definitions from [`fotg210-udc.h`](sources/bpf-next/drivers/usb/fotg210/fotg210-udc.h).
  - Integrates with Linux gadget core (`usb_add_gadget_udc`, `usb_gadget_giveback_request`), OTG/PHY notification, and platform IRQ plumbing.
- Risks:
  - File header says “supports Bulk transfer so far”, but non-EP0 capabilities advertise iso/bulk/int; visible implementation is much more bulk/control-shaped than full multi-transfer-type support.
  - `fotg210_ep_release()` zeroes `ep->epnum` before calling `fotg210_reset_tseq()`, so the reset path is invoked with endpoint 0 rather than the released endpoint.
  - `fotg210_start_dma()` maps OUT transfers with `DMA_FROM_DEVICE` but always unmaps with `DMA_TO_DEVICE`; that is a visible DMA-direction mismatch.
  - `fotg210_wait_dma_done()` busy-polls controller state and can spin in contexts where long polling is undesirable.
  - Control-request validation is narrow; many standard requests are either minimally handled or delegated to the gadget driver.
- Study notes:
  - Request lifecycle is `fotg210_ep_queue()` -> IRQ/DMA helpers -> `fotg210_done()`.
  - Endpoint 0 is partly controller-handled and partly delegated; follow `fotg210_setup_packet()` carefully to see which standard requests never reach the gadget driver.
  - FIFO/endpoint mapping is hardware-specific and non-obvious; `fotg210_fifo_ep_mapping()` is the key setup routine.
