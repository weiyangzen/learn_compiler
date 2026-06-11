# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/timer_start_delete_race.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_start_delete_race.c`
Purpose: race test between repeated timer start and repeated map element deletion. Important symbols: `timer_map`, `ITER_CNT`, callback `timer_cb`, syscall programs `start_timer` and `delete_elem`, and `cb_cnt`. Dependencies/integration: array map element is repeatedly reinitialized and armed while another program repeatedly deletes key `0`. Risks/study: intended detector is runtime memory tooling like KASAN; verifier acceptance is not the main point.
