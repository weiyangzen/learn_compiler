# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset_v1_hp.sh

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset_v1_hp.sh`
- Purpose: v1 hotplug regression test for forced task migration when a cpuset loses all CPUs.
- Important symbols: creates a child cpuset, binds a sleeping task, offlines `cpu1`, and asserts the task’s `/proc/$pid/cpuset` moves back to `/`.
- Dependencies: root, cpuset v1 mount, CPU1 being hotpluggable.
- Integration role: legacy v1 edge-case coverage for CPU hotplug behavior.
- Risks: directly offlines/online CPUs on the host; hardcodes CPU1 and mem node 0; can misbehave on systems without that topology.
- Study notes: short but high-impact test because it mutates global CPU online state.
