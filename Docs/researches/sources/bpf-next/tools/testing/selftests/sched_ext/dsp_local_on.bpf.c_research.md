# Research: sources/bpf-next/tools/testing/selftests/sched_ext/dsp_local_on.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/dsp_local_on.bpf.c`
Purpose: validates dispatching to explicit per-CPU local DSQs from `ops.dispatch()`. Key symbols: queue map of PIDs, rodata `nr_cpus`, enqueue that buffers PIDs, dispatch that selects either a random CPU or current task CPU based on allowed CPUs/migration state. Dependencies/integration: `scx_bpf_dsq_insert(... SCX_DSQ_LOCAL_ON | target ...)`, task lookup by PID, UEI exit recording. Risks/study notes: random target selection intentionally broadens coverage, but only within fully-allowed, migration-enabled tasks.
