# Research: sources/bpf-next/tools/testing/selftests/sched_ext/hotplug.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/hotplug.bpf.c`
Purpose: tests scheduler behavior on CPU online/offline events, both with explicit callbacks and without them. Key symbols: `exit_from_hotplug()`, sleepable `hotplug_cpu_online/offline`, two struct_ops tables `hotplug_cb_ops` and `hotplug_nocb_ops`, and flags from `hotplug_test.h`. Dependencies/integration: uses `scx_bpf_create_dsq()` in hotplug path to prove blocking kfunc eligibility, then exits with restart reason codes. Study note: covers kernel-driven hotplug restart and BPF-managed restart.
