# Research: sources/bpf-next/drivers/spi/spi-airoha-snfi.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-airoha-snfi.c`
- Purpose: SPI-NAND controller driver for Airoha SNFI hardware, supporting manual FIFO operations and DMA-assisted direct-map cache reads/writes through an NFI block.
- Important symbols: `struct airoha_snand_ctrl` holds two regmaps (`ctrl` and `nfi`) and the clock; `airoha_snand_supports_op()` distinguishes simple manual ops from page/cache-style ops; dirmap hooks implement accelerated cache access.
- Core logic: manual mode uses FIFO command/data primitives (`airoha_snand_set_fifo_op`, `write_data`, `read_data`, `exec_op`); DMA mode configures NFI registers, DMA-maps a controller-private cache buffer, and uses `dirmap_read` / `dirmap_write`.
- Dependencies: spi-mem, regmap MMIO, DMA API, platform resources for two register blocks, a `spi` clock, and compatible string matching.
- Integration role: specialized spi-mem backend for SPI-NAND, not a generic SPI controller; optimized around NAND cache read/program patterns and controller-specific opcodes/modes.
- Risks: opcode rewriting in dirmap paths is controller-specific; DMA path assumes `SPI_NAND_CACHE_SIZE` and 32-bit DMA mask; mode switching between manual and DMA must stay balanced on all error paths. The probe checks `"airoha,en7523-snand"` while the visible match table only lists `"airoha,en7581-snand"`, so reserved-mode handling appears unreachable from this snippet alone.
- Study notes: `spi_set_ctldata()` stores a per-device bounce/cache buffer used by dirmap operations; page-op detection is strict and controls whether wider buswidths are allowed.
