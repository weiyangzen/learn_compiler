# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/free_timer.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/free_timer.c`
Purpose: stress test freeing/replacing map values containing `bpf_timer` while callbacks may run on other CPUs. Important symbols are hash map `map`, `struct map_value`, busy-loop callback `timer_cb()`, loop callbacks `start_cb()`/`overwrite_cb()`, and syscall programs `start_timer`/`overwrite_timer`; study should focus on concurrent lifetime expectations and timer overwrite/free behavior.
