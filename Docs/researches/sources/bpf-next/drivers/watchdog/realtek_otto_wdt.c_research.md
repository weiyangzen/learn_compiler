# Research: sources/bpf-next/drivers/watchdog/realtek_otto_wdt.c

Source group: `group-003516-ec9de505fbe3`
Grouped report: `Docs/researches/groups/group-003516-ec9de505fbe3_research.md`

## `sources/bpf-next/drivers/watchdog/realtek_otto_wdt.c`
- Purpose/integration: watchdog-core driver for Realtek Otto MIPS platforms, modelling hardware’s two-phase timeout as Linux timeout + pretimeout.
- Key symbols/config: `otto_wdt_determine_timeouts()` chooses prescaler and phase tick split under `PHASE1/PHASE2` field limits; clock comes from `devm_clk_get_enabled`; optional firmware property `realtek,reset-mode` selects SOC/CPU/software reset behavior; phase1 IRQ calls `watchdog_notify_pretimeout()`.
- Risks/study notes: pretimeout cannot be disabled, so driver forces minimum effective timeout behavior; actual programmed timeout/pretimeout are rounded to tick geometry and written back into `wdev`; restart path disables phase1 IRQ and busy-waits for reset.
