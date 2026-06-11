# Research: sources/bpf-next/tools/sched/dl_bw_dump.py

Source group: `group-004568-d7b6571aca44`
Grouped report: `Docs/researches/groups/group-004568-d7b6571aca44_research.md`

## `sources/bpf-next/tools/sched/dl_bw_dump.py`
A `drgn` script for inspecting `struct dl_rq` bandwidth accounting on online CPUs by iterating `runqueues` and printing `running_bw`, `this_bw`, `extra_bw`, `max_bw`, and `bw_ratio`. It uses `for_each_possible_cpu(prog)` plus `per_cpu(runqueues, cpu_id)` and skips offline CPUs via `rq.online`. Integration is read-only kernel-memory inspection with defensive exception handling around structure drift and memory faults. Study note: this is a thin observability helper, so any semantic meaning comes directly from kernel scheduler field definitions, not from script-side processing.
