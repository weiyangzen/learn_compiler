# Research: sources/bpf-next/drivers/watchdog/keembay_wdt.c

Source group: `group-003514-f975d0ddfe88`
Grouped report: `Docs/researches/groups/group-003514-f975d0ddfe88_research.md`

## `sources/bpf-next/drivers/watchdog/keembay_wdt.c`
- Purpose/integration: Intel Keem Bay non-secure watchdog driver with both timeout and pretimeout IRQs, where secure firmware must clear interrupt state.
- Key symbols/dependencies: Memory-mapped non-secure registers (`TIM_WATCHDOG`, `TIM_WDOG_EN`, `TIM_WATCHDOG_INT_THRES`) are written only after a `WDT_UNLOCK`; timeout/pretimeout IRQ handlers use `arm_smccc_smc(WDT_INT_CLEAR_SMC, ...)`.
- Risks/study notes: Pretimeout handler disables future pretimeouts by setting pretimeout to zero before notifying; timeout IRQ forces `emergency_restart()`, so it acts as a hard escalation path; probe assumes the clock is already enabled and only reads its rate.
