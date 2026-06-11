# Research: sources/bpf-next/drivers/usb/musb/tusb6010_omap.c

Source group: `group-003448-064503fa2656`
Grouped report: `Docs/researches/groups/group-003448-064503fa2656_research.md`

## `sources/bpf-next/drivers/usb/musb/tusb6010_omap.c`
- Purpose: OMAP DMA-engine backend for TUSB6010 MUSB transfers.
- Important symbols: `struct tusb_omap_dma`, `struct tusb_omap_dma_ch`, `tusb_dma_controller_create/destroy`, `tusb_omap_dma_program`, `tusb_omap_dma_cb`, dmareq allocation helpers.
- Dependencies/configuration: depends on `musb_core.h`, `tusb6010.h`, Linux DMAEngine, and the TUSB endpoint/DMA mapping registers. Exported only when `CONFIG_USB_TUSB_OMAP_DMA` enables hooks from `tusb6010.c`.
- Integration role: implements `struct dma_controller` callbacks used by MUSB core, translates endpoint transfers into DMAEngine requests, updates MUSB CSR bits, and falls back to PIO for trailing 1..31 bytes.
- Risks: hardware errata dominate the design. The code rejects unaligned/short transfers, avoids async DMA in some cases, checks for corrupted `XFR_SIZE`, and mixes DMA with manual FIFO cleanup. It uses a global `dma_channel_pool[MAX_DMAREQ]`, so controller instances are not isolated. `phys_to_virt()` on `dma_addr` assumes a CPU-mapped memory model.
- Study notes: start with `tusb_omap_dma_program()` to see admissible transfers, then `tusb_omap_dma_cb()` for completion behavior. The distinction between shared `dmareq0` and multichannel allocation is key to understanding older vs newer silicon behavior.
