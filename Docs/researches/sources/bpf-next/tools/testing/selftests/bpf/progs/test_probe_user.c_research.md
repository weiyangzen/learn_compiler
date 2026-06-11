# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_probe_user.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_probe_user.c`
User-memory read/write selftest around `connect(2)` syscall arguments. `handle_sys_connect_common()` snapshots the old `sockaddr_in` with `bpf_probe_read_user()`, writes a replacement via `bpf_probe_write_user()`, and s390 gets an alternate `socketcall` path. It integrates as direct user-memory access coverage with architecture-specific syscall ABI handling.
