# Research: sources/bcc/libbpf-tools/cpudist.bpf.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/cpudist.bpf.c`
- Purpose/role: builds on-CPU or off-CPU time histograms per task/process/thread from scheduler switches.
- Key points: `start` stores last timestamp per PID, `hists` aggregates by chosen ID (`-1`, TGID, or TID), and `handle_switch` flips behavior based on `targ_offcpu`; `get_task_state()` from `core_fixes.bpf.h` is used to recognize runnable preempted tasks for on-CPU timing. Risks/study notes: histogram identity depends on runtime mode flags, and cross-task timing correctness relies on consistent `sched_switch` delivery.
