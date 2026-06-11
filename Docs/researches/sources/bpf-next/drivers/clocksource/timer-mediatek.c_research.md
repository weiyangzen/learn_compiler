# Research: sources/bpf-next/drivers/clocksource/timer-mediatek.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-mediatek.c`
Provides two MediaTek timer implementations: GPT-based timers (`mt6577`) with clocksource+sched_clock+clockevent, and system-timer-based one-shot events (`mt6765`). Core symbols are the GPT register helpers, `mtk_gpt_setup()`, `mtk_gpt_enable_irq()`, `mtk_gpt_init()`, `mtk_syst_*` routines, and the shared static `timer_of to`; dependencies are `timer-of.h`, clocksource MMIO helpers, and suspend/resume clockevent hooks. Integration role: GPT uses one channel as freerun clocksource and another as event source, while SYST mode is event-only with explicit IRQ clear semantics. Risks/study notes: one static `timer_of` services multiple compatibles, so only one init path is expected; suspend logic is tailored to ATF interaction; and the two implementations have materially different semantics behind the same source file.
