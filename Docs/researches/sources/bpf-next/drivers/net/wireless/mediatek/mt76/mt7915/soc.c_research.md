# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/soc.c

Source group: `group-002840-f115b285828f`
Grouped report: `Docs/researches/groups/group-002840-f115b285828f_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7915/soc.c`
- Purpose: MT7981/MT7986 SoC WMAC bring-up/shutdown path, including reset, GPIO/pinctrl selection, CONNINFRA setup, ADIE SPI access, efuse-based calibration, PLL/clock enable, WFSYS power-up, and platform-driver probe/remove.
- Important symbols: SPI helpers `mt76_wmac_spi_read/write/rmw`, sequencing functions like `mt7986_wmac_enable()`, `mt7986_wmac_disable()`, ADIE calibration/patch paths for 7975 vs 7976, and platform entrypoints `mt798x_wmac_probe/remove`.
- Dependencies: platform resources 0/1/2, reset controller `"consys"`, pinctrl states `"default"`/`"dbdc"`, reserved memory for EMI base, and many register macros from `regs.h`; depends on common `mt7915_mmio_probe`, WED init, IRQ handler, and device registration.
- Integration role: this is the SoC-specific bootstrap layer that makes the generic MT7915/MT7916 core usable on MT798x integrated Wi-Fi hardware before normal MAC/MCU code runs.
- Risks: heavy use of polling timeouts and magic register writes; subtle branch differences by SoC and ADIE type; one notable detail is `mt798x_wmac_sku_setup()` returns `0` even if SPI reads failed after `goto out`, which can mask setup errors.
- Study notes: read top-down as a power sequence: reset -> GPIO -> lockup release -> CONNINFRA -> SKU/ADIE detection -> ADIE config/calibration -> subsystem clocks -> WFSYS wake/power -> firmware-visible SKU update.
