# Research: sources/bpf-next/drivers/watchdog/starfive-wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/starfive-wdt.c`
Featureful StarFive watchdog driver abstracting two SoC variants (`JH7100`, `JH7110`) behind `struct starfive_wdt_variant`, including differences in register layout, unlock keys, interrupt-clear semantics, and whether reset happens after one or two timeout periods. Important logic includes `starfive_wdt_set_timeout()` converting seconds to hardware counts, `starfive_wdt_keepalive()`, `starfive_wdt_start/stop`, runtime/system PM handling, and `early_enable` support that can leave hardware running at boot. Integration spans DT match data, clocks, resets, runtime PM, and watchdog core helpers; risks are nuanced variant-dependent time-left math, manual unlock/lock sequencing around all register writes, and error-path complexity around PM/clocks.
