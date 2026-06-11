# Research: sources/bcc/tools/numasched.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/numasched.py`
- Purpose: traces task NUMA-node switches by sampling `bpf_get_numa_node_id()` on each scheduler switch and reporting changes per thread.
- Important symbols/config: `numaid_info` tracks last seen NUMA node per TID; filters for PID/TID are compiled into the tracepoint program, while `comm` filtering is done in userspace.
- Dependencies/integration: hooks `sched:sched_switch` tracepoint and emits `data_t` perf events with old/new node IDs and command name.
- Risks/study notes: it records the NUMA node seen when the current task executes the tracepoint, so interpretation is “task observed on node X at switch time,” not a migration reason; `comm` filtering in userspace means unwanted events still traverse perf output.
