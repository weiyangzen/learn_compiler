# Research: sources/bpf-next/drivers/dma/arm-dma350.c

Source group: `group-001259-088578d97af9`
Grouped report: `Docs/researches/groups/group-001259-088578d97af9_research.md`

## `sources/bpf-next/drivers/dma/arm-dma350.c`
- Purpose: Arm DMA-350 driver for memory-to-memory operations, using per-channel command-link programming to implement `memcpy` and optional `memset`.
- Important symbols:
  - `struct d350_desc`: software descriptor carrying a compact `command[16]` image plus transfer-size metadata.
  - `d350_prep_memcpy()` / `d350_prep_memset()`: synthesize linked-command images for channel registers.
  - `d350_start_next()`: replays the command image into channel registers and starts execution.
  - `d350_get_residue()` and `d350_tx_status()`: derive residue from live `CH_XSIZE/CH_XSIZEHI`.
  - `d350_irq()`: handles completion/error IRQs and propagates `tx_result`.
  - `d350_probe()`: validates IIDR/product ID, discovers channel capabilities, wires `virt-dma`, and registers the DMA device.
- Dependencies: `virt-dma`, direct MMIO, per-channel platform IRQs, DMA attributes for coherent vs non-coherent transaction config, hardware build config registers.
- Integration role: exposes `DMA_MEMCPY` always and `DMA_MEMSET` only if all initialized channels report wrap/fill capability.
- Risks:
  - Command encoding is positional and tightly coupled to `d350_start_next()`’s bit-driven register replay.
  - IRQ path assumes an active descriptor exists when channel status is nonzero.
  - Residue logic retries only a few times before trusting `CH_XSIZEHI/CH_XSIZE`.
  - Channels lacking command-link support are skipped rather than fatal, so exposed channel count may be lower than hardware count.
- Study notes: the key design is “software builds register write script, ISR completes current `virt-dma` descriptor, then next script is loaded.”
