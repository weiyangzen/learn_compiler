# Research: sources/bpf-next/tools/testing/selftests/net/hsr/hsr_ping.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/hsr/hsr_ping.sh`
Purpose: End-to-end HSR ping validation for HSR version 0 and version 1, with optional VLAN subinterface coverage and optional IPv4-only mode.

Important symbols/configuration: `setup_hsr_interfaces` creates a 3-node HSR ring in three namespaces and builds `hsr1`/`hsr2`/`hsr3` with configurable `version`. `do_ping_tests` performs initial full-mesh pings, waits for `/sys/kernel/debug/hsr/.../node_table` entries to merge, then runs longer duplicate-sensitive ping tests. `setup_vlan_interfaces` adds VLAN ID 2 over the HSR master on all nodes. `run_vlan_tests` checks `ethtool -k ... vlan-challenged` before attempting VLAN tests.

Dependencies: `hsr_common.sh`, `ip`, `ethtool`, HSR debugfs node tables.

Integration role: Primary functional regression for HSR control/data plane, including duplicate suppression after node-table convergence.

Risks: The node-table merge wait depends on debugfs path availability and a sentinel MAC of `00:00:00:00:00:00`. VLAN test gating looks inverted at first glance but intentionally runs when `vlan-challenged` is `off`.

Study notes: The longer ping phase exists specifically because duplicates are expected before supervision frames have merged node identities.
