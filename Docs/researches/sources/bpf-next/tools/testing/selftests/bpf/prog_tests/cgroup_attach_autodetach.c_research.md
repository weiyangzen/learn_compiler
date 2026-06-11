# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_attach_autodetach.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_attach_autodetach.c`
Purpose: checks asynchronous auto-detach of cgroup-attached programs after cgroup teardown and last-fd release.

Important symbols/configuration: `prog_load()` builds a trivial `BPF_PROG_TYPE_CGROUP_SKB` allow program. The test attaches two such progs to a cgroup, verifies traffic runs, intentionally holds extra memory (`malloc(4MB)`) to pin the original cgroup, closes program/cgroup FDs, removes the cgroup without explicit detach, then polls `bpf_prog_get_fd_by_id()` until programs disappear.

Dependencies/integration: uses raw program-loading helpers and cgroup environment helpers; traffic trigger is shell `ping`.

Risks: timing-sensitive due to asynchronous cleanup; loop waits up to ~5 seconds per program. It tests lifecycle behavior rather than packet semantics.

Study notes: the important invariant is that cgroup membership/object lifetime can outlive user FDs, but programs should still vanish once cleanup completes.
