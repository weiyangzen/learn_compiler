## `sources/bpf-next/drivers/dma/amd/qdma/qdma.c`
- Purpose: platform `dmaengine` driver for AMD QDMA in memory-mapped mode, handling indirect context programming, queue/ring setup, descriptor submission, interrupt aggregation, and device registration.
- Important symbols:
  - `qdma_get_field()` / `qdma_set_field()`: generic bitfield extraction/insertion over multiword context/register images.
  - `qdma_prog_context()`: serialized indirect context read/write/clear path via `ctxt_lock`.
  - `qdma_alloc_queues()`, `qdma_alloc_queue_resources()`: per-direction queue objects plus coherent descriptor-ring allocation.
  - `qdma_hw_enqueue()`: converts SG entries into hardware MM descriptors, tracks partial progress in `qdma_mm_vdesc`.
  - `qdma_queue_isr()`: drains interrupt aggregation ring, advances queue completion state, completes `virt-dma` descriptors, and rearms ring CIDX.
  - `amd_qdma_probe()`: resource mapping, identifier check, HW info fetch, queue/IRQ init, `dma_device` registration.
- Dependencies: `regmap` MMIO access, `virt-dma`, platform data from `linux/platform_data/amd_qdma.h`, coherent DMA memory, external register layout tables `qdma_regos_default`/`qdma_regfs_default`.
- Integration role: exposes `DMA_SLAVE | DMA_PRIVATE` channels in both `DMA_MEM_TO_DEV` and `DMA_DEV_TO_MEM`; queue selection is direction-based via `qdma_filter_fn()`.
- Risks:
  - Context writes assume zeroed buffers; `qdma_set_field()` only ORs bits and never clears.
  - Interrupt completion path assumes hardware/software descriptor accounting stays consistent; `qdma_queue_isr()` walks `vchan_next_desc()` without much defensive checking.
  - Error handling is shallow: global errors are logged/acked, but no queue reset or recovery path is visible.
  - IRQ numbering depends on platform resource layout (`queue_irq_start = res->start + 1`, error IRQ is previous vector).
- Study notes: this file is centered on QDMA’s indirect-context model and aggregated interrupt ring semantics; read it alongside the bitfield/struct definitions in `qdma.h`.

## `sources/bpf-next/drivers/dma/amd/qdma/qdma.h`
- Purpose: shared hardware/driver definition header for the AMD QDMA driver, including register-field enums, descriptor formats, queue/device state, and constants that shape the MMIO/context ABI.
- Important symbols/configuration:
  - Register abstractions: `enum qdma_reg_fields`, `enum qdma_regs`, `struct qdma_reg_field`, `struct qdma_reg`.
  - Queue/context enums: `enum qdma_ctxt_type`, `enum qdma_ctxt_cmd`, `enum qdma_desc_size`, `enum qdma_queue_op_mode`.
  - Descriptor ABI: `struct qdma_mm_desc` is packed 32-byte MM descriptor layout.
  - Software state: `struct qdma_mm_vdesc`, `struct qdma_queue`, `struct qdma_intr_ring`, `struct qdma_device`.
  - Defaults: `QDMA_DEFAULT_RING_SIZE`, `QDMA_CTXT_REGMAP_LEN`, `QDMA_INTR_RING_SIZE`, `QDMA_MM_DESC_MAX_LEN`.
  - Interrupt entry bitfields: `QDMA_INTR_MASK_*`.
- Dependencies: `dmaengine`, `regmap`, `platform_device`, and private `../../virt-dma.h`; external register-map arrays are declared but not defined here.
- Integration role: this is effectively the local hardware contract for `qdma.c`; platform glue and register-table definitions elsewhere must match these enums and layouts.
- Risks:
  - Several constants encode hardware assumptions directly, especially ring sizing and interrupt-ring indexing.
  - `idx_mask = ring_size - 2` in users of this header depends on the unusual default ring-size convention.
  - Some struct fields are present for forward use or cross-file consistency, but not all are exercised in the visible implementation.
- Study notes: treat this header as the map for decoding QDMA context images and interrupt ring entries.

## `sources/bpf-next/drivers/dma/apple-admac.c`
- Purpose: `dmaengine` driver for Apple ADMAC audio DMA, focused on cyclic audio streaming with hardwired channel directions and a small hardware descriptor/report ring.
- Important symbols:
  - `admac_alloc_sram_carveout()` / `admac_free_sram_carveout()`: per-direction SRAM slice allocator for channel-local cache/FIFO backing.
  - `admac_prep_dma_cyclic()`: only visible prep path; builds cyclic transfer descriptors in software.
  - `admac_cyclic_write_one_desc()` / `admac_cyclic_write_desc()`: fills the 4-slot hardware descriptor ring.
  - `admac_cyclic_read_residue()`: heuristic residue calculation from report-ring occupancy plus residue register.
  - `admac_interrupt()` + `admac_handle_status_desc_done()`: IRQ handling and period accounting.
  - `admac_device_config()`: programs bus width and FIFO threshold/limit from `dma_slave_config`.
- Dependencies: OF/OF-DMA, reset controller, tasklets, `dmaengine`, direct MMIO access, one IRQ among four possible outputs, `dma-channels` DT property.
- Integration role: registers an OF DMA controller; clients request channels by one-cell phandle index, and direction is implicit from channel parity (`admac_chan_direction()`).
- Risks:
  - Functionality is intentionally narrow: cyclic audio-style DMA only, no generic SG slave path.
  - SRAM allocator is bounded by a 32-bit bitmap and the documented 64K maximum SRAM window.
  - Residue reporting is approximate and relies on carefully ordered but non-atomic hardware reads.
  - Descriptor lifetime depends on `terminate_all()` + `synchronize()` correctly draining tasklets before freeing.
- Study notes: channel odd/even numbering decides RX/TX, and the driver keeps separate submitted/issued/current lists mainly to satisfy dmaengine semantics around long-lived cyclic transfers.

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

## `sources/bpf-next/drivers/dma/at_hdmac.c`
- Purpose: Atmel AHB DMA controller driver supporting memcpy, interleaved, memset, memset SG, slave SG, and cyclic DMA, with linked-list descriptors allocated from DMA pools.
- Important symbols:
  - Hardware descriptor types: `struct at_lli`, `struct atdma_sg`, `struct at_desc`.
  - Prep paths: `atc_prep_dma_memcpy()`, `atc_prep_dma_interleaved()`, `atc_prep_dma_memset()`, `atc_prep_dma_memset_sg()`, `atc_prep_slave_sg()`, `atc_prep_dma_cyclic()`.
  - Execution/completion: `atc_dostart()`, `at_dma_interrupt()`, `atdma_handle_chan_done()`.
  - Residue logic: `atc_get_llis_residue()` uses repeated `DSCR`/`CTRLA` sampling to stabilize active-descriptor accounting.
  - OF integration: `at_dma_xlate()` allocates per-client `at_dma_slave` config and chooses peripheral/interface fields from DT args.
  - Power management: suspend/resume preserves cyclic state and channel config.
- Dependencies: `virt-dma`, DMA pools, clock control, OF/OF-DMA, AT91 DT bindings, raw MMIO, platform IRQ.
- Integration role: capability mask varies by matched SoC data (`at91sam9rl` vs `at91sam9g45`); registers a DMAengine device and optionally an OF DMA controller.
- Risks:
  - Uses busy waits for channel disable and interrupt-status draining.
  - Cyclic suspend/resume depends on consumers pausing channels correctly; driver warns and forces pause otherwise.
  - `BUG_ON()` is still used in slave-channel resource allocation.
  - Residue logic can fail with `-ETIMEDOUT` if descriptor pointer never stabilizes within retry budget.
- Study notes: this is a classic virt-dma wrapper around hardware LLIs; descriptor pools and DT-translated `chan->private` are central to the slave path.

## `sources/bpf-next/drivers/dma/at_xdmac.c`
- Purpose: newer Atmel/Microchip XDMAC driver with richer linked-list descriptors, slave/cyclic/interleaved/memcpy/memset support, tasklet-based completion, and runtime/system PM integration.
- Important symbols:
  - SoC abstraction: `struct at_xdmac_layout` captures register-layout and feature differences (`sdif`, `axi_config`).
  - Descriptor model: `struct at_xdmac_desc` embeds hardware LLD, dmaengine descriptor, transfer list linkage, and `active_xfer` state.
  - Submission/execution: `at_xdmac_tx_submit()`, `at_xdmac_start_xfer()`, `at_xdmac_advance_work()`.
  - Prep builders: `at_xdmac_prep_slave_sg()`, `at_xdmac_prep_dma_cyclic()`, `at_xdmac_prep_interleaved()`, `at_xdmac_prep_dma_memcpy()`, `at_xdmac_prep_dma_memset()`, `at_xdmac_prep_dma_memset_sg()`.
  - Completion/error path: `at_xdmac_interrupt()` stores per-channel IRQ state, `at_xdmac_tasklet()` completes or reports errors.
  - Status/PM: `at_xdmac_tx_status()` computes residue from `CNDA/CUBC/CC`, while suspend/resume paths preserve cyclic channels and runtime PM references.
- Dependencies: DMA pools, OF DMA, AT91 XDMAC DT argument macros, clock + runtime PM, tasklets, platform IRQ, layout match data.
- Integration role: registers an OF DMA controller for multiple compatible SoCs and exposes broad DMAengine capabilities including `DMA_PRIVATE`.
- Risks:
  - Runtime PM reference management is distributed across start, pause, terminate, suspend, and active-descriptor helpers; correctness is subtle.
  - `tx_status()` assumes the active transfer list is populated and performs multi-register residue reconstruction with retry heuristics.
  - Failure paths frequently splice descriptor lists back into the free list; list integrity is important for recovery.
  - Cyclic state is tracked with separate user/internal pause bits, increasing state-machine complexity.
- Study notes: the driver’s core idea is a reusable DMA-pool-backed descriptor graph plus per-layout register handling; descriptor “view” selection (`NDV1/2/3`) determines which hardware fields reload from memory.
