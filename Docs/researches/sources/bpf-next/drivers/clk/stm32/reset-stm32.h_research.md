# Research: sources/bpf-next/drivers/clk/stm32/reset-stm32.h

Source group: `group-001185-63425b557d1d`
Grouped report: `Docs/researches/groups/group-001185-63425b557d1d_research.md`

## `sources/bpf-next/drivers/clk/stm32/reset-stm32.h`
- Purpose: header for the generic STM32 reset controller.
- Important symbols:
  - `struct stm32_reset_cfg`: per-reset register offset, bit index, and whether the reset uses set/clear semantics.
  - `struct clk_stm32_reset_data`: per-SoC reset description passed into `stm32_rcc_reset_init()`, including optional `reset_lines[]`, count, and `clear_offset`.
  - `stm32_rcc_reset_init()` declaration.
- Dependencies/configuration: expects Linux reset framework types to be visible from includers; this header itself does not include them.
- Integration role: SoC RCC drivers fill `clk_stm32_reset_data` and optionally `stm32_reset_cfg` tables; `clk-stm32-core.c`/`clk-stm32mp1.c` call the init function.
- Risks:
  - `ops` exists in `clk_stm32_reset_data` but is unused by `reset-stm32.c`; it may be vestigial or reserved for future extension.
  - Minimal includes mean consumers must already have compatible type declarations in scope.
- Study notes: the reset API surface is much smaller than the clock API; most SoC-specific complexity lives in the table data, not code.
