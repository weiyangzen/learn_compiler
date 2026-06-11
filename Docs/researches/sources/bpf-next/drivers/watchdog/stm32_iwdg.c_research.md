# Research: sources/bpf-next/drivers/watchdog/stm32_iwdg.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/stm32_iwdg.c`
STM32 independent watchdog driver using LSI clock timing, optional peripheral clock, and optional early-wakeup interrupt support on newer variants. Main implementation is `stm32_iwdg_start()`, which derives prescaler/reload/early-warning values from `wdd->timeout`, `wdd->pretimeout`, and `wdt->rate`, programs `IWDG_PR/RLR/EWCR`, polls `IWDG_SR`, and reloads via key writes; `stm32_iwdg_irq_init()` upgrades `wdd->info` to include pretimeout when IRQ support is present. Integration uses DT-compatible data (`stm32` vs `stm32mp1`), clocks, optional wake IRQ, and watchdog core; study risks are hardware write-only limitations, timeout/pretimeout recomputation on every active change, and dependency on accurate LSI rate.
