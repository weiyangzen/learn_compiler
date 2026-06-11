# Research: sources/bpf-next/include/clocksource/timer-davinci.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/clocksource/timer-davinci.h`
Purpose: configuration contract for the TI DaVinci timer/clocksource driver. Key symbols/config: IRQ index enum, `davinci_timer_cfg` describing register/IRQ resources and optional compare-register mode, plus `davinci_timer_register()`. Dependencies/integration: used during platform registration with a `struct clk` and resource descriptions. Risks/study notes: the comment highlights a special split-timer mode where the bottom half is reused for both roles and IRQ wiring must match the chosen compare register.
