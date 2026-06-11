# Research: sources/bpf-next/drivers/dma/apple-admac.c

Source group: `group-001259-088578d97af9`
Grouped report: `Docs/researches/groups/group-001259-088578d97af9_research.md`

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
