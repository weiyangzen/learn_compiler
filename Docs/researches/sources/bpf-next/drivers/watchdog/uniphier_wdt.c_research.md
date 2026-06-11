# Research: sources/bpf-next/drivers/watchdog/uniphier_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/uniphier_wdt.c`
UniPhier watchdog implemented over a syscon regmap, with timeout restricted to powers of two seconds from 1 to 128. Important symbols are `WDTTIMSET`, `WDTRSTSEL`, `WDTCTRL`, helper trio `__uniphier_watchdog_{start,stop,restart}`, and `uniphier_watchdog_set_timeout()` which rounds requests up with `roundup_pow_of_two()` and restarts hardware if already active. Integration relies on obtaining the parent syscon regmap, forcing reset selection to `WDTRSTSEL_RSTSEL_BOTH`, and watchdog core registration; study risks are timeout coercion, poll-based sequencing on `WDTCTRL_STATUS`, and dependence on parent-node topology.
