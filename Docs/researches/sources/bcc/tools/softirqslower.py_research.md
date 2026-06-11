# Research: sources/bcc/tools/softirqslower.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/softirqslower.py`
- Purpose: emits individual softirq latency events above a threshold instead of interval summaries.
- Important symbols: per-CPU arrays `raise` and `entry` store `counter{ts,not_first}` by softirq vector; stages are `SOFTIRQ_ENTRY` and `SOFTIRQ_EXIT`; `event_collect()` sends `data{stage,vec,cpu,delta_ns,task}`.
- Dependencies/config: raw tracepoints `softirq_raise`, `softirq_entry`, `softirq_exit`; optional CPU filter and mandatory threshold substitution through `DELTA_FILTER`.
- Integration role: complements `softirqs.py` by surfacing outliers with per-event context rather than aggregates.
- Risks/study notes: TODO branches for duplicate/missed events are unimplemented; first observed event per vector is special-cased with `not_first`; stage labels are positional and must stay aligned with the enum.
