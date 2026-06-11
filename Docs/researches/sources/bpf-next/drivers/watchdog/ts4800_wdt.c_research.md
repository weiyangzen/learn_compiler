# Research: sources/bpf-next/drivers/watchdog/ts4800_wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/ts4800_wdt.c`
TS-4800 watchdog driver using a syscon regmap “feed register” with only a few supported encodings and no readable state. Central pieces are the timeout map `{2,10}` seconds to feed values, `ts4800_wdt_set_timeout()` choosing the first adequate supported timeout, and `start/stop` writing either the feed value or `TS4800_WDT_DISABLE`. Integration depends on parsing a `syscon` phandle plus register offset from DT and uses devm watchdog registration; risks are coarse timeout support, write-only hardware state, and the fact that “keepalive” is represented by reusing `start` semantics.
