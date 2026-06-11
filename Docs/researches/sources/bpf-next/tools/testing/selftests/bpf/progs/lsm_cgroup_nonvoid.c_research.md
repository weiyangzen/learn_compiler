# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_cgroup_nonvoid.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_cgroup_nonvoid.c`
Purpose: tiny test for a cgroup LSM hook that is conceptually void-like from a policy perspective. The function returns `0` from `inet_csk_clone`; the file exists to validate interface handling rather than logic. Integration role is negative coverage around return-type expectations.
