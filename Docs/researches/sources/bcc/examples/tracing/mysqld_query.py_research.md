# Research: sources/bcc/examples/tracing/mysqld_query.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/mysqld_query.py`
- Purpose: traces MySQL query strings through a USDT `query__start` probe.
- Key symbols/config: BPF program reads first USDT argument as query pointer, copies up to 128 bytes, and prints via trace pipe; Python enables the probe on the target PID using `USDT`.
- Integration/risk/study notes: depends on MySQL built with DTrace/USDT probe support; filename says `mysqld_query.py` but usage/help string mentions `mysqld_latency`, which looks stale.
