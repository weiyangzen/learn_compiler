# Research: sources/bpf-next/drivers/mfd/stm32-lptimer.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/stm32-lptimer.c`
**Purpose:** STM32 low-power timer parent that builds a regmap/clock context, detects hardware capabilities, and populates child nodes. **Key symbols:** `stm32_lptimer_detect_hwcfgr()`, encoder fallback probe `stm32_lptimer_detect_encoder()`, `stm32_lptimer_regmap_cfg`. **Dependencies/integration:** uses `devm_regmap_init_mmio_clk()` with clock name `"mux"`, then `devm_of_platform_populate()`; children consume `struct stm32_lptimer` via parent drvdata. **Risks/study notes:** hardware capability detection is partially heuristic: if `HWCFGR1` reads zero it falls back to writing/reading `STM32_LPTIM_ENC`; side effects on `CFGR` are carefully undone but still worth checking against hardware docs.
