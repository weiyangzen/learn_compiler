# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset_prs.sh

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset_prs.sh`
- Purpose: exhaustive shell-driven matrix test for cpuset v2 partition root state, effective CPU masks, remote partitions, hotplug interactions, isolated CPUs, and inotify on partition invalidation.
- Important symbols: giant `TEST_MATRIX` and `REMOTE_TEST_MATRIX` encode state transitions compactly; `set_ctrl_state()` interprets symbolic commands like `C`, `P`, `X`, `O`, `T`; `check_effective_cpus()`, `check_cgroup_states()`, and `check_isolcpus()` validate outcomes; `run_state_test()` and `run_remote_state_test()` execute the matrices.
- Dependencies: root, writable cpuset v2 hierarchy, CPU hotplug sysfs, optional debugfs scheduler data, generated helper `wait_inotify`, and at least 8 CPUs.
- Integration role: the most comprehensive cpuset-partition regression driver in this subset, complementing the smaller C tests.
- Risks: very environment-sensitive and timing-sensitive; uses sleeps and retries to wait for propagation; hotplug operations can disturb the host; correctness depends on textual mini-language parsing staying aligned with the test matrices.
- Study notes: treat this as a domain-specific state machine tester. The matrix notation is the main artifact, not the shell mechanics.
