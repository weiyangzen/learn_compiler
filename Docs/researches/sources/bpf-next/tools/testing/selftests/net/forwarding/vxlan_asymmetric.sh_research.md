# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_asymmetric.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_asymmetric.sh`
Purpose: IPv4 selftest for asymmetric VXLAN L2/L3 forwarding across a local bridge/VRF switch, a spine VRF, and a remote netns VTEP. It exercises local-to-local, local-to-remote, ARP decapsulation, and ARP suppression behavior.

Important symbols/configuration: `ALL_TESTS` selects `ping_ipv4`, `arp_decap`, `arp_suppression`. `hx_create`/`hx_destroy` build VRF-backed hosts with permanent gateway neighbors. `switch_create`/`ns_switch_create` instantiate `br1`, two VXLAN devices (`vx10` VNI 1000, `vx20` VNI 2000), SVIs `vlan10`/`vlan20`, gateway macvlans, bridge self VLANs/FDB entries, and disable `rp_filter`. `macs_populate` and `macs_initialize` preinstall VXLAN FDB and `extern_learn` neighbor state. `arp_suppression` toggles `neigh_suppress` on `vx10` and inspects remote ARP visibility with tc stats.

Dependencies: `lib.sh` helpers such as `vrf_create`, `forwarding_enable`, `in_ns`, `ping_test`, `tc_rule_stats_get`, `setup_wait`, and external commands including `ip`, `bridge`, `tc`, `arping`.

Integration role: Part of forwarding selftests validating bridge/VXLAN behavior when VLANs are terminated locally and also extended to a remote VTEP, with explicit control-plane seeding instead of dynamic learning.

Risks: Order-sensitive teardown/setup; stale neighbor/FDB state would change outcomes. ARP suppression assertions depend on tc filter counters in `ns1`. Disabling `rp_filter` is essential; missing restore paths would leak host sysctl state outside the test.

Study notes: The asymmetric design uses local SVIs as default gateways while VXLAN only extends L2 reachability for host MAC/IP entries. The ARP decap test intentionally removes SVI neighbor cache entries to ensure remote ARP frames are decapsulated and handled correctly.
