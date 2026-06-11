# Research: sources/bpf-next/arch/arm/mach-omap2/board-n8x0.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/board-n8x0.c`
Purpose: board-specific legacy pdata glue for Nokia N800/N810/N810 WiMAX, covering USB, SPI, MMC, Menelaus PMIC, and late GPIO lookup tables. Important symbols: `board_caps`, `n8x0_usb_init()`, `n8x0_mmc_*` helpers, `mmc1_data`, `n8x0_menelaus_platform_data`, `n8x0_legacy_init()`. Dependencies/integration: depends on DT-compatible matching to classify board, then registers SPI board info, USB TUSB6010 config, MMC power/cover callbacks, and Menelaus services. Risks/study notes: lots of board policy is embedded here, especially slot multiplexing/power control via Menelaus; MMC behavior differs materially between N800 and N810.
