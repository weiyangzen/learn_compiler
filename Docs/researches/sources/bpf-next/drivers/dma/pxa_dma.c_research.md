# Research: sources/bpf-next/drivers/dma/pxa_dma.c

Source group: `group-001268-8fefb01e09ef`
Grouped report: `Docs/researches/groups/group-001268-8fefb01e09ef_research.md`

## `sources/bpf-next/drivers/dma/pxa_dma.c`
- **Purpose:** DMAengine driver for Marvell/PXA PDMA. It supports `memcpy`, slave SG, and cyclic transfers using the `virt-dma` framework plus per-channel hardware descriptor pools.
- **Important symbols/configuration:** Hardware register macros (`DCSR`, `DDADR`, `DCMD`, etc.), descriptor structs `pxad_desc_hw`/`pxad_desc_sw`, channel/physical-channel split (`pxad_chan`, `pxad_phy`), and alignment constants `PDMA_ALIGNMENT`, `PDMA_MAX_DESC_BYTES`. The “updater descriptor” created by `set_updater_desc()` is a notable completion-detection mechanism.
- **Dependencies:** Uses `virt-dma`, DMA pools, platform data / OF DMA translation, wait queues, and `linux/dma/pxa-dma.h`. Driver registration goes through `dmaenginem_async_device_register()`, not the plain async helper.
- **Integration role:** Virtual channels are mapped dynamically onto free physical channels by `lookup_phy()`, respecting priority. Descriptors are built in software, linked via `ddadr`, queued through `virt-dma`, then launched onto a physical channel with DRCMR mapping and DALGN alignment control.
- **Notable behavior:** The driver supports “hot chaining” (`pxad_try_hotchain()`), where new work is attached to an active hardware chain if alignment state permits. Misalignment is tracked both per-descriptor and per-channel because it changes the DALGN hardware bit and affects whether chaining is safe.
- **Risks:** Completion is inferred indirectly through the updater descriptor and address comparisons, so descriptor corruption or unexpected controller behavior could confuse residue/completion logic. Channel termination and physical-channel release are intertwined with DRCMR remapping, DALGN state, and `virt-dma` queues, making races possible if lock ordering changes.
- **Study notes:** The main execution model is: build N transfer descriptors plus 1 updater descriptor, optionally hot-chain onto a running channel, then let IRQs move completed `virt_dma_desc`s from `desc_issued` to completion. `pxad_residue()` is worth reading closely because it reconstructs in-flight progress from live hardware addresses.
