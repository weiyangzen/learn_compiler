# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/access_map_in_map.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/access_map_in_map.c`
- Purpose: BPF-side regression program for concurrent access/replacement of inner maps inside map-in-map containers.
- Important symbols/config: defines one reusable `inner_map`, then both `outer_array_map` and `outer_htab_map` with that inner map preseeded in `.values`; `tgid` gates execution; `acc_map_in_map()` looks up a nonexistent key, then key 0, and repeatedly updates the inner map.
- Dependencies/integration: exposed through four attach points: kprobe and sleepable fentry variants for both array-of-maps and hash-of-maps; uses `SYS_PREFIX "sys_getpgid"` as the trigger.
- Risks/study notes: the loop is intended to keep touching the “old” inner map while userspace replaces it, so the interesting behavior is lifetime/safety under map replacement, not the stored value itself.
