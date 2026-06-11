# Research: sources/bpf-next/drivers/usb/gadget/udc/goku_udc.c

Source group: `group-003425-475682b3b8e9`
Grouped report: `Docs/researches/groups/group-003425-475682b3b8e9_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/goku_udc.c`
- Purpose: PCI gadget driver for Toshiba TC86C001 (“Goku-S”), a full-speed controller with ep0 plus three semi-configurable bulk/interrupt endpoints. It supports both PIO and limited DMA modes.
- Important symbols/configuration: static `use_dma` controls DMA policy, but the `module_param()` block is compiled out under `#if 0`, so this build hardwires the default; endpoint ops are in `goku_ep_ops`, gadget ops in `goku_ops`; ep0 state is tracked by `enum ep0state`; IRQ handling is centralized in `goku_irq()`.
- Data path: non-control transfers use either FIFO PIO (`write_fifo()`, `read_fifo()`, `pio_advance()`) or controller DMA (`start_dma()`, `dma_advance()`, `abort_dma()`). Request lifecycle is conventional Linux gadget style: `goku_queue()`, `done()`, `nuke()`, `goku_dequeue()`.
- Control path/integration: `ep0_setup()` decodes setup packets from per-register fields, handles a small amount of standard control logic locally, and delegates the rest to `driver->setup()`. `goku_match_ep()` exposes the hardware’s fixed endpoint strengths to composite gadget drivers.
- Dependencies: bound as a PCI driver, relies on `goku_udc.h` for BAR0 register layout, uses USB gadget mapping helpers for DMA, and optionally exposes state through procfs under `CONFIG_USB_GADGET_DEBUG_FILES`.
- Risks visible here: comments explicitly document unreliable OUT-DMA semantics for short-packet termination and shaky DMA abort behavior; runtime DMA tuning is effectively disabled by the dead `module_param` block; `stop_activity()` immediately re-enables host detection if a gadget driver is still bound, which is correct for reconnect behavior but makes teardown logic worth studying carefully.
- Study notes: this driver is older and much more register-imperative than the Freescale/GR drivers. Understanding the split between hardware-handled standard requests (`reqmode`) and software-handled exceptions is key to following ep0 behavior.
