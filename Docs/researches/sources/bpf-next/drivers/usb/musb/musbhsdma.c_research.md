# Research: sources/bpf-next/drivers/usb/musb/musbhsdma.c

Source group: `group-003447-8ba81bf3327d`
Grouped report: `Docs/researches/groups/group-003447-8ba81bf3327d_research.md`

## `sources/bpf-next/drivers/usb/musb/musbhsdma.c`
- Purpose: implementation of Mentor’s built-in HSDMA engine as a `dma_controller` backend for MUSB.
- Important symbols: `struct musb_dma_controller`, `struct musb_dma_channel`; channel ops `dma_channel_allocate()`, `dma_channel_release()`, `dma_channel_program()`, `dma_channel_abort()`; IRQ handler `dma_controller_irq()`; constructors `musbhs_dma_controller_create()` / `_noirq()` and destructor `musbhs_dma_controller_destroy()`.
- Dependencies: `musb_core.h`, `musb_dma.h`, platform IRQ resources, register helpers for DMA block and endpoint CSRs.
- Integration role: plugs into common host/gadget code through the abstract DMA controller API; platform glue such as OMAP enables it via `platform_ops`.
- Risks: strict 4-byte alignment requirement for RTL >= 1.8, channel state machine depends on `status` transitions being correct, TX completion handling must manipulate `DMAENAB/DMAMODE/TXPKTRDY` in the required order, and spurious IRQ recovery scans channels heuristically.
- Study notes: compare this backend with the common DMA call sites in `musb_gadget.c` and `musb_host.c`; the `desired_mode` and `actual_len` semantics are what those higher layers consume.
