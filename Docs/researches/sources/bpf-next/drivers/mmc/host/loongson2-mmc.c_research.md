# Research: sources/bpf-next/drivers/mmc/host/loongson2-mmc.c

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/loongson2-mmc.c`
- Purpose: Loongson-2K family MMC/SDIO/eMMC host driver with per-SoC pdata hooks covering register layout scope, DMA implementation, data-byte reordering quirks, timeout workarounds, and CMD48 suppression.
- Important symbols: `struct loongson2_mmc_host` holds active request/state, regmap, resource/clock, DMA resources, bus width, and SoC-specific `pdata`; `enum loongson2_mmc_state` models response/data completion ordering; `struct loongson2_mmc_pdata` is the main variation point for 0300/0500/1000/2000.
- Configuration surface: the file defines a large register/bitfield map, two DMA models (external DMAengine vs internal descriptor DMA), a DLL/DDR setup path for DDR50/MMC DDR52, and SoC routing register programming for external DMA selection.
- Dependencies: regmap-backed MMIO, MMC core and SDIO signaling, regulators, DMAengine or coherent descriptor DMA, DT match data, optional clock-frequency property for ACPI-style cases, and threaded IRQ handling.
- Integration role: probe selects pdata from `of_match`, requests resources, sets up DMA/clock/IRQ infrastructure, parses MMC properties, and exposes generic MMC ops with SDIO IRQ ack support.
- Risks/study notes: the threaded IRQ worker unmaps SG on every completion path before checking whether DMA is actually complete, while the hard IRQ uses `host->dma_complete` to defer finalization; understanding whether double-unmap or early-unmap is avoided depends on the surrounding DMA semantics. Reordering helpers mutate DMA buffers in place for specific commands (`ACMD13/22/51`, `CMD30`, `SD_SWITCH`), which is protocol-specific and easy to miss during debugging.
