# Research: sources/bpf-next/drivers/rtc/rtc-ntxec.c

Source group: `group-003146-5d99e4037694`
Grouped report: `Docs/researches/groups/group-003146-5d99e4037694_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ntxec.c`
- Purpose: RTC access layer for the Netronix embedded controller using parent `ntxec` regmap services.
- Important symbols: write/read register IDs `NTXEC_REG_*`, `ntxec_read_time()` coherence retry, `regmap_multi_reg_write()` in `ntxec_set_time()`.
- Dependencies/integration: child platform device of the EC MFD; RTC device inherits OF node from parent with `device_set_of_node_from_dev()`.
- Risks: no alarm, offset, or wake functionality; weekday is neither read nor written; correctness depends on the EC providing atomic enough register semantics for the retry loop.
- Study notes: write path zeros seconds first to avoid minute/hour/day overflow while programming the remaining fields; range is extended to year 2255.
