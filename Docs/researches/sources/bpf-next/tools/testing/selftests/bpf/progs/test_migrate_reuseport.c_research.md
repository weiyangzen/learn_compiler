# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_migrate_reuseport.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_migrate_reuseport.c`
Reuseport migration selftest with an auxiliary XDP ACK-dropper. Important symbols are `reuseport_map`, `migrate_map`, state counters for different migration points, and `migrate_reuseport()` using `reuse_md->migrating_sk`, `bpf_get_socket_cookie()`, and `bpf_sk_select_reuseport()`. It integrates as advanced socket-migration behavior coverage tied to TCP state.
