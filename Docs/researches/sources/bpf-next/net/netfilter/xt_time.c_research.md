# Research: sources/bpf-next/net/netfilter/xt_time.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_time.c`
- Purpose: `time` match for date ranges, weekday masks, monthday masks, and daytime windows, optionally in local timezone and with contiguous overnight windows.
- Key symbols: `localtime_1/2/3()` reconstruct human-readable time components from seconds since epoch; `time_mt()` applies date/daytime/weekday/monthday filters in order; `time_mt_check()` validates flags and daytime values.
- Dependencies/integration: uses `ktime_get_real_seconds()` and the global kernel timezone `sys_tz`.
- Risks/study notes: comments explicitly reject using skb timestamps because of clock-type and qdisc side effects. The hardcoded `days_since_epoch[]` table only spans 1970-2039 in this implementation, despite 32-bit userspace date fields allowing later timestamps.
