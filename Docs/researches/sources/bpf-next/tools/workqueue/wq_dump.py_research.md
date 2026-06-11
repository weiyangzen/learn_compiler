# Research: sources/bpf-next/tools/workqueue/wq_dump.py

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/workqueue/wq_dump.py`
`drgn` script that dumps workqueue topology, pools, mappings, rescuers, and NUMA node activity. Important helpers are `cpumask_str()`, `wq_type_str()`, and the several reporting loops over `worker_pool_idr`, `workqueues`, and affinity scope globals from `prog`. Risk: the final NUMA-disabled branch calls `printf()` instead of `print()`, which would fail in Python.
