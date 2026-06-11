# Research: sources/bpf-next/drivers/usb/gadget/udc/udc-xilinx.c

Source group: `group-003431-0b76196b8105`
Grouped report: `Docs/researches/groups/group-003431-0b76196b8105_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/udc-xilinx.c`
- Purpose: USB gadget/UDC driver for a Xilinx USB peripheral core, exposing `usb_gadget_ops`, `usb_ep_ops`, endpoint queueing, control transfer handling, IRQ handling, optional DMA, probe/remove, and PM hooks.
- Important symbols/config: register offsets/masks (`XUSB_*`), state structs (`xusb_udc`, `xusb_ep`, `xusb_req`), ping-pong endpoint buffering, endian-selectable MMIO accessors (`xudc_{read,write}32{,_be}`), and DT flag `xlnx,has-builtin-dma`.
- Dependencies/integration: binds as a platform driver on `xlnx,usb2-device-4.00.a`; integrates with the Linux gadget framework via `usb_add_gadget_udc()`, endpoint ops, gadget driver callbacks (`setup`, `suspend`, `resume`, `disconnect`), DMA mapping helpers, clk framework, and OF probing.
- Risks: heavy statefulness around EP0 setup/data/status phases; IRQ path unlocks around gadget callbacks and completions; DMA path busy-waits with `udelay()` from interrupt context; several OUT/read paths use `memcpy_toio()` with normal-memory destinations, which is unusual and worth verification; endpoint halt/queue behavior depends on ping-pong buffer flags staying consistent.
- Study notes: follow `xudc_probe()` -> `xudc_eps_init()` -> `xudc_start()` for lifecycle, then `xudc_irq()` -> `xudc_ctrl_ep_handler()` / `xudc_nonctrl_ep_handler()` for runtime; for transfers, `xudc_ep_queue()` funnels into `xudc_{read,write}_fifo()` and optionally `xudc_{dma_send,dma_receive}()`.
