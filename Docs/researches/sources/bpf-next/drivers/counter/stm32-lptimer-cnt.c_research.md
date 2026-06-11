# Research: sources/bpf-next/drivers/counter/stm32-lptimer-cnt.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/stm32-lptimer-cnt.c`
Purpose: STM32 low-power timer Counter/encoder driver with optional quadrature support depending on parent MFD capabilities. Important symbols are `stm32_lptim_is_enabled()`, `stm32_lptim_setup()`, `stm32_lptim_set_enable_state()`, count/function/action/ceiling/enable callbacks, and the two alternate static count descriptors (`enc` vs `in1`). Dependencies include the STM32 LPTIM MFD register definitions, regmap, clock control, pinctrl PM helpers, and Counter core. Integration role: exposes one count with mode-selectable simple counter or quadrature encoder semantics. Risks/study notes: many setters gate on hardware disabled state, `function_read()` only recognizes quadrature when polarity is both-edges, and suspend/resume manually tears down/recreates the active mode to avoid disturbing sibling MFD users.
