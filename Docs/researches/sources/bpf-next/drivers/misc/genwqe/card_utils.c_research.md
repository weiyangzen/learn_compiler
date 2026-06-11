# Research: sources/bpf-next/drivers/misc/genwqe/card_utils.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/genwqe/card_utils.c`
- Purpose: low-level utility layer for MMIO access, custom CRC32, DMA-coherent allocation, user-page pinning/mapping, GenWQE SGL construction, FFDC extraction, VF-window access, and card reset/setup helpers.
- Important symbols/configuration: `__genwqe_readq/writeq/readl/writel()` are raw big-endian MMIO accessors with fault injection hooks; `genwqe_init_crc32()`/`genwqe_crc32()` implement the hardware polynomial not provided by generic kernel CRCs; `genwqe_user_vmap()/vunmap()` pin and DMA-map user pages; `genwqe_alloc_sync_sgl()/setup_sgl()/free_sync_sgl()` build the GenWQE chained 8-entry SGL format.
- Dependencies/integration: used by nearly every GenWQE source file. Queue code depends on MMIO and DMA allocation; char-device code depends on user mapping/SGL helpers; debugfs depends on FFDC readers; sysfs depends on clock/type helpers.
- Risks/study notes: lots of hardware-contract logic lives here despite the “utils” name. Pay attention to endian conversions, page pin lifecycle, DMA direction currently hardcoded as `DMA_BIDIRECTIONAL`, and the SGL block-compaction logic in `genwqe_setup_sgl()`.
