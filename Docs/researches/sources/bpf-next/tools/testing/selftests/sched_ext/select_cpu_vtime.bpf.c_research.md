# Research: sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_vtime.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_vtime.bpf.c`
Purpose: validates direct vtime dispatch from `ops.select_cpu()` into a non-built-in DSQ, with vtime accounting updated on running/stopping. Important symbols: `VTIME_DSQ`, `vtime_now`, `task_vtime()`, `select_cpu_vtime_select_cpu()`, `dispatch()`, `running()`, `stopping()`, `enable()`, and `consumed`. Dependencies/integration: uses `scx_bpf_dsq_insert_vtime()` plus explicit DSQ creation in sleepable init. Study note: this is a compact example of a vtime scheduler with direct-dispatch ingress and dispatch-time local consumption.
