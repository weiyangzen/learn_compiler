# Research: sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/Util.py

Source group: `group-004535-fe449087eae4`
Grouped report: `Docs/researches/groups/group-004535-fe449087eae4_research.md`

## `sources/bpf-next/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/Util.py`
- Purpose: Python utility functions for time formatting, simple stats, terminal clearing, syscall/audit helpers.
- Important symbols: `avg`, `nsecs*`, `add_stats`, `clear_term`, `syscall_name`, `strerror`, audit-package bootstrap.
- Dependencies: `errno`, `os`, optional `audit` Python package.
- Integration role: common support library for Python perf scripts.
- Risks: `nsecs_str` accidentally returns a 1-tuple because of trailing comma; `add_stats` computes a rolling average by pairwise averaging, not a true mean; audit initialization prints advisory text at import time if missing.
- Study notes: several scripts depend on its syscall-name and time helper conventions.
