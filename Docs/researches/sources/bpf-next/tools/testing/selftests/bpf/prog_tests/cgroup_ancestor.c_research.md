# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_ancestor.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_ancestor.c`
Purpose: validates ancestor cgroup ID lookup from a TC egress program.

Important symbols/configuration: `setup_network()` creates a netns, brings up loopback, and attaches `log_cgroup_id` at egress. `send_datagram()` emits a single IPv6 UDP packet. `check_ancestors_ids()` compares four captured IDs against root, current, test cgroup, and zero for out-of-range level.

Dependencies/integration: uses `cgroup_ancestor.skel.h`, cgroup/network helpers, and tc attach APIs.

Risks: assumes stable ancestor ordering and that the process is joined to the intended cgroup before traffic. Network namespace setup failure dominates test fragility.

Study notes: the expected levels here are explicit: level 0 is root, then current namespace root/current/test cgroup lineage as observed by the hidden program.
