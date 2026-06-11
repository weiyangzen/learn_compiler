# Research: sources/bpf-next/tools/perf/scripts/python/stat-cpi.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/stat-cpi.py`
- Purpose: computes CPI (`cycles / instructions`) for perf stat interval samples, keyed by `(time, cpu, thread)`.
- Important symbols/config: `data` stores raw values by synthesized string key; `times`, `threads`, and `cpus` record observed dimensions; `stat__interval()` prints CPI for the current interval.
- Dependencies/integration: hooks perf stat-generated callbacks such as `stat__cycles*`, `stat__instructions*`, and `stat__interval`.
- Risks/study notes: `get()` assumes both events exist for every `(time,cpu,thread)` combination and will raise on sparse data; list-based uniqueness tracking is O(n).
