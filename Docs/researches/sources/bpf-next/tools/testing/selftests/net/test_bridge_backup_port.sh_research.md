# Research: sources/bpf-next/tools/testing/selftests/net/test_bridge_backup_port.sh

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_bridge_backup_port.sh`
- Purpose: shell regression suite for bridge backup-port and backup-nexthop-ID forwarding with VXLAN-backed failover.
- Important topology/config: two switch namespaces (`sw1`, `sw2`) with bridges, VLAN-aware VXLAN `vx0`, dummy `swp1`, underlay veth, and routed loopbacks; tests cover `backup_port`, `backup_nhid`, invalid `backup_nhid`, ping-based bidirectional failover, and a torture loop.
- Core helpers: `tc_check_packets()` reads packet counters through `tc -j -s ... | jq`; `bridge_link_check()` inspects bridge port state JSON; `run_cmd()`/`log_test()` implement the result harness.
- Integration role: validates how bridge FDB forwarding redirects from a failed physical port to VXLAN, and whether traffic uses configured FDB nexthops vs standard VXLAN FDB entries.
- ABI/config dependencies: requires root plus `ip`, `bridge`, `tc`, `mausezahn`, `jq`, and iproute2 support for `backup_nhid`; relies on `lib.sh` helpers such as `setup_ns`, `busywait`, and cleanup.
- Risks/study notes: many checks are packet-counter based rather than end-to-end payload validation; invalid-nexthop cases explicitly assert host stability by observing VXLAN TX drops instead of remote receipt.
