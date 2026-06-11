# Research: sources/bpf-next/scripts/gdb/linux/tasks.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/tasks.py`
Task/thread enumeration helpers and simple commands. Important pieces are `task_lists()`, `get_task_by_pid()`, `get_thread_info()`, and the exported `lx_task_by_pid`, `lx-ps`, `lx_thread_info`, and `lx_thread_info_by_pid`. Dependencies are `lists` and `utils.container_of` over `init_task`-anchored kernel lists. Risks are modest: correctness assumes the task and thread lists are intact and that the `thread_info` layout heuristic matches the target kernel.
