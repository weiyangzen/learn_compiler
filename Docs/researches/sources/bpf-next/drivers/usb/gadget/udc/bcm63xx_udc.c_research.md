# Research: sources/bpf-next/drivers/usb/gadget/udc/bcm63xx_udc.c

Source group: `group-003423-c0a6aeb18bf6`
Grouped report: `Docs/researches/groups/group-003423-c0a6aeb18bf6_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/bcm63xx_udc.c`
- Purpose: Linux UDC driver for BCM63xx high/full-speed USB device hardware. It bridges the gadget API to Broadcom USBD + IUDMA blocks, with explicit ep0 state-machine handling and per-endpoint DMA rings.
- Important symbols: `bcm63xx_udc`, `bcm63xx_ep`, `iudma_ch`, `bcm63xx_req`; fixed endpoint metadata in `bcm63xx_ep_info[]`; DMA topology in `iudma_defaults[]`; module params `use_fullspeed` and `irq_coalesce`; ep0 states in `enum bcm63xx_ep0_state`.
- Dependencies: Linux gadget core, DMA mapping, workqueues, debugfs, Broadcom SoC headers (`bcm63xx_*`, register macros, `bcm_enet_desc`). Hardware access is split between USBD registers and per-channel DMA register windows.
- Integration role: probe maps two MMIO resources, allocates BD rings, requests one control IRQ plus six DMA IRQs, registers `usb_gadget_ops`, and exposes debugfs state dumps. `bcm63xx_udc_start/stop/pullup` coordinate clocks, PHY mode, FIFO setup, and gadget binding.
- Risks: endpoint layout is largely hardcoded to a CDC/RNDIS-oriented hardware configuration; RX coalescing is explicitly documented as less reliable; shutdown/reset paths rely on workqueue-driven ep0 sequencing; `bcm63xx_init_udc_hw()` returns `0` even after `iudma_init()` failure, so probe can miss initialization errors.
- Study notes: ep0 is the core complexity. Hardware auto-acks some standard requests, so the driver “spoofs” `SET_CONFIGURATION`/`SET_INTERFACE` back into the gadget driver. Normal data endpoints use queued `usb_request` lists plus DMA completion ISR chaining.
