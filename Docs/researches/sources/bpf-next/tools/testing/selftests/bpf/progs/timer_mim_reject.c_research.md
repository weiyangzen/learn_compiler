# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/timer_mim_reject.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_mim_reject.c`
Purpose: negative map-in-map timer test where a timer is initialized with the wrong inner map pointer. Important symbols: `inner_map`, `inner_map2`, timer-bearing inner hash value, and `test1`. Dependencies/integration: retrieves two inner-map pointers from `outer_arr`, stores the value in one, but calls `bpf_timer_init()` with the other. Risks/study: expected failure is about map/timer ownership matching; section itself is ordinary `fentry`.
