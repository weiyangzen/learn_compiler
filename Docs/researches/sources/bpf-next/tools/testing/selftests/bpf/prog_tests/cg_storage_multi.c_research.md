# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cg_storage_multi.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cg_storage_multi.c`
Purpose: tests behavior of multiple cgroup-storage-backed programs in three models: egress-only, isolated by attach type, and shared across attach points.

Important symbols/configuration: helpers `assert_storage()`, `assert_storage_noexist()`, and `connect_send()` drive verification. `test_egress_only()`, `test_isolated()`, and `test_shared()` attach different skeleton programs to parent/child cgroups and assert invocation counts plus storage contents keyed either by `bpf_cgroup_storage_key` or raw cgroup ID.

Dependencies/integration: depends on cgroup/network helpers and three generated skeletons. Uses real UDP traffic between child cgroup processes and a local server.

Risks: behavior depends on hierarchical cgroup execution order and on BPF-side storage updates not visible here. The tests assume clean cgroup state and successful joins.

Study notes: useful for distinguishing isolated storage (`attach_type` included in key) from deliberately shared storage keyed only by cgroup identity.
