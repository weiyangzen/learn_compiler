# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/timer_crash.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer_crash.c`
Purpose: regression test for corrupted timer pointers embedded in map values. Important symbols: `amap` and `hmap` with `struct map_elem { bpf_timer; bpf_spin_lock; }`, globals `pid` and `crash_map`, and `sys_enter` on `fentry/do_nanosleep`. Dependencies/integration: overwrites a map value with a crafted pointer-like payload, then triggers array-map replacement cleanup or explicit `bpf_timer_cancel()` for hash maps. Risks/study: intentionally hostile state mutation; useful for studying timer cleanup paths on map update/delete.
