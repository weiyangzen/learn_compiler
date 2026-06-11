# Research: sources/bpf-next/drivers/dma/sh/usb-dmac.c

Source group: `group-001270-04e5defda458`
Grouped report: `Docs/researches/groups/group-001270-04e5defda458_research.md`

## `sources/bpf-next/drivers/dma/sh/usb-dmac.c`
- **Purpose:** Renesas USB DMAC driver using `virt-dma`, focused on slave SG transfers between USB FIFOs and memory with fixed 32-byte hardware transfer granularity.
- **Core structures:** `usb_dmac_desc` is a flexible-array virtual descriptor containing copied SG metadata, current SG index, saved residue, and `done_cookie`. `usb_dmac_chan` caches descriptors in `desc_got` and `desc_freed` lists to avoid per-transfer allocation churn.
- **Execution model:** `usb_dmac_chan_start_desc()` pops the next issued virtual descriptor, sets `chan->desc`, and starts SG element 0. `usb_dmac_chan_start_sg()` programs `SAR/DAR/TCR/TEND/CHCR` for the current segment; IRQ completion either advances to the next SG entry or completes the descriptor and starts the next one.
- **Resource management:** `usb_dmac_desc_get()` reuses a sufficiently large freed descriptor if possible, otherwise allocates one with `kzalloc_flex()`. `usb_dmac_virt_desc_free()` returns descriptors to the free list instead of freeing immediately.
- **Status / residue:** the driver preserves final residue in the descriptor so `tx_status()` can still report something meaningful after `DMA_COMPLETE`. In-progress residue comes from current `SAR` or `DAR`, not `TCR`, because the comment says `USB_DMATCR` is unsuitable for residue calculation.
- **Integration role:** OF DMA provider with a simple fixed-channel filter (`dma_spec->args[0]` must match the hardware channel index). Probe enables runtime PM, initializes global DMAC state, sets up per-channel IRQs, and registers a slave-only DMAengine device.
- **Visible risks:** `usb_dmac_soft_reset()` iterates over channel count but repeatedly calls `usb_dmac_chan_is_busy(uchan)` instead of checking each channel, so the “any channel busy” test is likely wrong in the visible code. `usb_dmac_chan_halt()` always triggers soft reset logic, so shutdown/reset interactions are worth checking carefully.
- **Study notes:** this is a compact virt-dma driver. The main things to understand are descriptor reuse, SG-at-a-time hardware programming, and the special `TEND` handling for short final transactions.
