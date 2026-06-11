# Research: sources/bpf-next/drivers/bcma/core.c

Source group: `group-001058-bb614553469c`
Grouped report: `Docs/researches/groups/group-001058-bb614553469c_research.md`

## `sources/bpf-next/drivers/bcma/core.c`
- Purpose: low-level BCMA core control operations.
- Important symbols/config: `bcma_core_is_enabled()`, `bcma_core_disable()`, `bcma_core_enable()`, `bcma_core_set_clockmode()`, `bcma_core_pll_ctl()`, `bcma_core_dma_translation()`, local polling helper `bcma_core_wait_value()`.
- Dependencies: BCMA MMIO accessors/constants, jiffies/delay helpers.
- Integration role: shared primitive layer for reset, clock, PLL-resource, and DMA-mode handling used by higher-level BCMA core drivers.
- Risks/study notes: several operations only warn on timeout and still continue; `bcma_core_enable()` always returns 0; DMA translation falls back to `BCMA_DMA_TRANSLATION_NONE` after logging an unknown host type.
