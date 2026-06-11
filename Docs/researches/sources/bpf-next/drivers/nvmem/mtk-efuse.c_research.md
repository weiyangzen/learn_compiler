# Research: sources/bpf-next/drivers/nvmem/mtk-efuse.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/mtk-efuse.c`
Purpose: byte-addressable MediaTek efuse provider with optional DT cell post-processing.

Important symbols: `mtk_reg_read()` does raw byte MMIO reads; `mtk_efuse_fixup_dt_cell_info()` installs `mtk_efuse_gpu_speedbin_pp()` for narrow `gpu-speedbin*` cells so a raw value `0..7` becomes a bitmask. Probe also registers a separate `mtk-socinfo` platform device.

Dependencies/integration: OF platform driver, legacy fixed OF cells, optional match-data-driven post-processing.

Risks/study notes: side-effect registration of `mtk-socinfo` is integration-specific and independent of NVMEM itself. Post-processing is name-based and partial-string matched, so DT cell naming matters.
