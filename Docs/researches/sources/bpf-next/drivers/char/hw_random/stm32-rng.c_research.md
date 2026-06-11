# Research: sources/bpf-next/drivers/char/hw_random/stm32-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/stm32-rng.c`
Feature-rich STM32 RNG driver with runtime/system PM support, seed-error concealment paths, optional conditional reset support, and DT-controlled configuration/lock behavior for newer STM32MP variants. Key pieces are the per-SoC `stm32_rng_data` configuration (`cr`, `nscr`, `htcr`, `nb_clock`, `has_cond_reset`), the seed-error recovery helpers, and clock-rate restraint via `RNG_CR_CLKDIV` to honor `max_clock_rate`. Risks/study notes: resume handling is subtle and easy to regress; in particular, the conditional-reset resume poll expression is non-obvious and worth close review, and the driver’s behavior depends materially on DT booleans like `clock-error-detect` and `st,rng-lock-conf`.
