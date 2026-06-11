# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_v1v2.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_v1v2.c`
- Purpose: verifies a cgroup connect hook drops IPv4 connections both in plain cgroup-v2 mode and in a mixed cgroup-v1/v2 setup using classid. `run_test()` loads `connect4_dropper`, attaches `connect_v4_dropper`, optionally joins classid, and expects `connect_to_fd_opts()` to fail with `EPERM`.
- Dependencies/integration: depends on `connect4_dropper.skel.h`, `cgroup_helpers.h`, `network_helpers.h`; `test_cgroup_v1v2()` first proves baseline connectivity without BPF, then repeats under policy. Risks/study notes: strong dependence on environment support for classid setup and exact `EPERM` behavior.
