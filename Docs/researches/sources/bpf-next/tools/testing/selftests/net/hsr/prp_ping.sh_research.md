# Research: sources/bpf-next/tools/testing/selftests/net/hsr/prp_ping.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/hsr/prp_ping.sh`
Purpose: Baseline PRP connectivity and duplicate-suppression tests, with optional IPv4-only mode and VLAN subinterface coverage.

Important symbols/configuration: `setup_prp_interfaces` builds two namespaces linked by two veth pairs and creates `prp1`/`prp2` as `type hsr ... proto 1`. `do_ping_tests` runs initial and long pings for IPv4 and IPv6. `setup_vlan_interfaces` adds VLAN ID 2 over the PRP master devices. `run_vlan_ping_tests` uses `ethtool` `vlan-challenged` feature state to decide whether VLAN testing is possible.

Dependencies: `hsr_common.sh`, `ip`, `ethtool`.

Integration role: PRP analogue of `hsr_ping.sh`, but with a simpler two-node topology.

Risks: Same string-parsing caveats as other ping-based scripts. No debugfs convergence wait exists here, so behavior assumes PRP does not need the same merge stabilization step.

Study notes: PRP is modeled through the HSR device type with `proto 1`, which is the main implementation detail to remember.
