# Research: sources/bpf-next/drivers/usb/gadget/udc/lpc32xx_udc.c

Source group: `group-003426-1fb5f72eb5a8`
Grouped report: `Docs/researches/groups/group-003426-1fb5f72eb5a8_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/lpc32xx_udc.c`
- Purpose: Linux USB gadget UDC driver for LPC32xx SoCs. It wraps the LPC32xx device controller, an external ISP1301/STOTG04 transceiver over I2C, EP0 FIFO transfers, and DMA-backed non-control endpoints.
- Important symbols/configuration:
  - `struct lpc32xx_udc`: central controller state: gadget, platform resources, clock, transceiver client, DMA tables/pool, endpoint array, VBUS/pullup/power state, work items, suspend/EP0 state.
  - `struct lpc32xx_ep` and `struct lpc32xx_request`: per-endpoint/per-request wrappers around `usb_ep` and `usb_request`; non-EP0 requests may carry a DMA descriptor (`lpc32xx_usbd_dd_gad`).
  - Large register/mask block defines the protocol engine, FIFO, DMA, and command interface.
  - `controller_template`: statically defines 16 logical endpoints, their caps, maxpacket, and hardware endpoint base mapping.
  - OF match: `"nxp,lpc3220-udc"`.
- Dependencies:
  - Kernel USB gadget core (`usb_gadget_ops`, `usb_ep_ops`, `usb_add_gadget_udc`).
  - Platform/MMIO/IRQ/clock APIs.
  - I2C SMBus access to ISP1301-compatible transceiver.
  - DMA coherent allocation for UDCA and a DMA pool for descriptors.
  - Optional `debugfs` state dump under `driver/udc`.
- Integration role:
  - `probe()` wires resources, configures the transceiver, allocates DMA backing, requests four IRQs (LP, HP, DMA, transceiver/VBUS), initializes endpoint state, and registers the gadget.
  - `lpc32xx_start()`/`lpc32xx_stop()` bind and unbind the gadget driver; VBUS and pullup state control whether the controller clocks and protocol engine are active.
  - EP0 is handled synchronously in FIFO mode; all other realized endpoints use DMA completion plus endpoint interrupts for deferred ZLPs.
- Risks:
  - `udc_ep0_out_req()` increments `req->req.actual` by `bufferspace`, not by the actual bytes returned in `tr`; short OUT packets can overcount.
  - In `udc_handle_dev()`, suspend/resume paths set `poweron` but call `schedule_work(&udc->pullup_job)` instead of `power_job`; visible mismatch suggests transceiver power handling may be wrong.
  - Several protocol-engine waits are busy loops with debug logging only on timeout; recovery is limited.
  - `lpc32xx_start()` forces `gadget.is_selfpowered = 1`, which may encode a board assumption rather than hardware discovery.
- Study notes:
  - Read the file in layers: register/command macros, transceiver bring-up (`isp1301_*`), protocol helpers, endpoint queueing, DMA completion, then IRQ/top-level gadget ops.
  - EP numbering is subtle: 16 logical endpoints map onto 32 hardware endpoints via `hwep_num_base` plus direction.
