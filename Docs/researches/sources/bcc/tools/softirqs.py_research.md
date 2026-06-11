# Research: sources/bcc/tools/softirqs.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/softirqs.py`
- Purpose: summarizes softirq activity either as counts, cumulative time, or log2 histograms.
- Important symbols: `start` map keyed by `{pid,cpu}` to store entry timestamp/vector; `dist` histogram keyed by `{vec,slot}`; `vec_to_name()` mirrors kernel softirq names.
- Dependencies/config: uses `irq:softirq_entry` and `irq:softirq_exit` tracepoints; CLI mutually excludes `--events` from time-based modes; optional CPU filter is compiled into the BPF program.
- Integration role: one script covers three modes by substituting either count-only or timing tracepoint bodies and either histogram or sum storage.
- Risks/study notes: time accounting is keyed by current `pid_tgid` plus CPU, so odd nesting/missed exits show up as “missed start”; softirq name table is hard-coded and must track kernel additions manually.
