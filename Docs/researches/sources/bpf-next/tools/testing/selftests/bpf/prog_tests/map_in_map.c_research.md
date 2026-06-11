# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_in_map.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/map_in_map.c`
- Purpose: covers concurrent access/update safety for map-in-map plus hash-table-of-maps update/delete edge cases.
- Important symbols/config: `test_map_in_map_access()` runs one thread repeatedly replacing an inner map while another triggers a BPF program that accesses the old map; helper routines `add_del_fd_htab()`, `overwrite_fd_htab()`, `lookup_delete_fd_htab()`, `batched_lookup_delete_fd_htab()` validate user API behavior for outer hash maps.
- Dependencies/integration: uses `access_map_in_map.skel.h`, `update_map_in_htab.skel.h`, threads/barriers, and `SYS_getpgid` as the in-BPF access trigger.
- Risks/study notes: concurrency path is timing-sensitive but barrier-coordinated; good study file for observing which map-of-map operations are intentionally unsupported (`lookup_and_delete` on htab of maps).
