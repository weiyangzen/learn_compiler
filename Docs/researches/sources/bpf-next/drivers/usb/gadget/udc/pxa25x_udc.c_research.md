# Research: sources/bpf-next/drivers/usb/gadget/udc/pxa25x_udc.c

Source group: `group-003428-dd65599b731b`
Grouped report: `Docs/researches/groups/group-003428-dd65599b731b_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/pxa25x_udc.c`
- Purpose: legacy PXA25x/IXP4xx full-speed gadget UDC driver using PIO, not DMA. It virtualizes fixed on-chip endpoints for gadget drivers while working around significant controller errata and protocol “automagic”.
- Important symbols/configuration: register/bit macros for `UDCCR`, `UDCCS*`, `UICR*`, `USIR*`; singleton driver identifiers `driver_name`, `memory`, `the_controller`; endpoint methods in `pxa25x_ep_ops`; device methods in `pxa25x_udc_ops`; EP0 state machine helpers like `ep0start()`, `handle_ep0()`, `ep0_idle()`.
- Dependencies: platform device API, platform data `pxa2xx_udc_mach_info`, optional GPIO pullup control or board callback `udc_command`, clock API, USB OTG/PHY hooks, debugfs, and the companion header for structure layout and debug helpers.
- Integration role: registers one statically allocated UDC instance, exposes fixed endpoint inventory to the gadget core, drives PIO transfers through `write_fifo()`/`read_fifo()`, handles USB reset/suspend/resume in `pxa25x_udc_irq()`, and gates host visibility with software pullup plus `pullup()` state logic.
- Design characteristics: endpoint configuration is mostly fixed by silicon; `pxa25x_ep_enable()` primarily validates descriptors against hardwired endpoint capabilities. Control transfers are heavily stateful because hardware handles parts of standard requests and has errata around setup/status timing.
- Risks: driver is singleton/static (`memory`), so multi-instance support is intentionally absent. Synchronization is mostly via `local_irq_save()` instead of per-endpoint spinlocks, matching old SoC assumptions but making reentrancy reasoning important. The comments explicitly document broken `SET_INTERFACE`, unreliable DMA, and control-path errata; those are not incidental, they shape the API limits. The probe path dereferences `dev->mach` fields after `dev_get_platdata()` with no visible null check, so platform data appears required.
- Study notes: read `handle_ep0()` closely; it encodes most controller quirks. Then follow `pxa25x_ep_queue()` to see how immediate PIO service and IRQ-driven continuation interact. The long static `memory` initializer is also important because it defines the endpoint topology the rest of the driver assumes.
