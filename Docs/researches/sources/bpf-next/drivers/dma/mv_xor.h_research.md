# Research: sources/bpf-next/drivers/dma/mv_xor.h

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mv_xor.h`
- Purpose: shared register, descriptor, pool, and struct definitions for the Marvell XOR driver.
- Important symbols/configuration: `MV_XOR_SLOT_SIZE=64`, `MV_XOR_POOL_SIZE`, `MV_XOR_MIN_BYTE_COUNT`, register access macros for low/high MMIO blocks, interrupt cause masks, MBUS window macros, and endian-specific `struct mv_xor_desc` layouts with `mv_phy_src_idx()` to compensate for descriptor swapping on big-endian systems.
- Integration/study notes: `struct mv_xor_chan` embeds dmaengine objects, slot lists, descriptor pool addresses, dummy buffers for `DMA_INTERRUPT`, and saved suspend state; `struct mv_xor_device` caches MBUS window ranges used by `mv_xor_add_io_win()`.
- Risks: `mv_hw_desc_slot_idx()` shifts by 5 bytes (`<< 5`) despite `MV_XOR_SLOT_SIZE` being 64 bytes, which is inconsistent on its face and worth verifying against actual usage; several constants reuse the same bit position in different fields, so field context matters when reading the driver.
