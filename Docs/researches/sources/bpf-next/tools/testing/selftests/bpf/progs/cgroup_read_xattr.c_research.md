# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_read_xattr.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_read_xattr.c`
Helper-heavy cgroup xattr test using `bpf_cgroup_from_id`, `bpf_cgroup_read_xattr`, CSS iteration, ancestor lookup, sleepable vs non-sleepable LSM hooks, and embedded `bpf_misc.h` annotations for expected verifier outcomes. Study focus is trusted cgroup pointer lifetime and the explicit RCU requirement for sleepable CSS iteration.
