# Research: sources/bpf-next/drivers/clocksource/timer-imx-gpt.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-imx-gpt.c`
This is the main i.MX GPT driver covering multiple hardware generations via `enum imx_gpt_type` and `struct imx_gpt_data` function tables. Important symbols are the per-generation setup/IRQ helpers, `mxc_clocksource_init()`, `mxc_clockevent_init()`, `_mxc_timer_init()`, and the `TIMER_OF_DECLARE()` matrix mapping compatibles to init functions; dependencies are DT clocks/IRQs/MMIO, ARM delay-timer support, and the generic clocksource/clockevent framework. Integration role: one GPT instance becomes both clocksource/sched_clock and one-shot clockevent, with compatibility quirks for i.MX6DL handled in `imx31_timer_init_dt()`. Risks/study notes: one-instance static policy, weak cleanup on partial init failures, unchecked `clk_prepare_enable()` return on some paths, and subtle generation-specific programming differences concentrated in the `imx_gpt_data` tables.
