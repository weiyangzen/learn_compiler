# Research: sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch.bpf.c`
Purpose: validates explicit direct dispatch to built-in local/global DSQs from `ops.select_cpu()`. Key symbols: idle test via `scx_bpf_test_and_clear_cpu_idle()`, fallback `scx_bpf_pick_idle_cpu()`, and final `scx_bpf_dsq_insert()` to `SCX_DSQ_LOCAL` or `SCX_DSQ_GLOBAL`. Integration: simple scheduler whose success is “no crash/eject under load”. Study note: useful minimal example of manual direct-dispatch logic.
