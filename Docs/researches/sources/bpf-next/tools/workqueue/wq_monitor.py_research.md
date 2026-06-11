# Research: sources/bpf-next/tools/workqueue/wq_monitor.py

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/workqueue/wq_monitor.py`
Periodic `drgn` monitor for aggregate workqueue stats. `WqStats` sums per-`pool_workqueue` counters and can print either a table or a Python dict; filters are regex-based and `SIGINT` stops the loop. Risks are that “json” mode does not actually emit JSON, and output depends on kernel stats field availability.
