# Research: sources/bpf-next/drivers/devfreq/governor_simpleondemand.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/governor_simpleondemand.c`
- Polling governor implementing load-based scaling from `devfreq_dev_status`: pushes to max when utilization crosses `upthreshold`, holds near hysteresis band, otherwise derives a proportional target.
- Important symbols: defaults `DFSO_UPTHRESHOLD=90`, `DFSO_DOWNDIFFERENTIAL=5`; optional `struct devfreq_simple_ondemand_data` overrides thresholds; event handler delegates monitor lifecycle and interval changes to core helpers.
- Integration/risk notes: arithmetic rescales very large `busy_time`/`total_time` to avoid overflow; final formula uses `dfso_upthreshold - dfso_downdifferential / 2` without extra parentheses, so review intended precedence carefully; governor exposes `polling_interval` and `timer` sysfs attrs via core.
