# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_ipv6.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d_ipv6.sh`
Purpose: IPv6-underlay/dual-stack-overlay version of the 802.1d VXLAN bridge test, covering IPv4 and IPv6 payload reachability, flood/unicast handling, TTL/TOS/ECN semantics, and config reapplication.

Important symbols/configuration: `source tc_common.sh` adds tc helper flags like `$TC_FLAG`. `switch_create` uses IPv6 VTEP addresses and installs clsact qdiscs on `$rp1` and `$swp1` for packet-path verification. `ping_ipv4` and `ping_ipv6` verify both encapsulation through `$rp1` and decapsulation toward `$swp1` via tc flower filters. Flood and unicast logic mirrors the IPv4-only script but matches ICMPv6 for flood accounting. `vxlan_encapped_ping_do` builds minimal IPv6-in-VXLAN payloads for ECN decap tests.

Dependencies: `lib.sh`, `tc_common.sh`, `ip`, `bridge`, `tc`, `$MZ`.

Integration role: Extends the 1d VXLAN coverage to IPv6 transport and mixed payload families, with explicit inspection of encapsulated and decapsulated packets.

Risks: The IPv6 packet builder uses compact nibble-form traffic class strings like `"0:1"`; it is easy to misread but deliberate for the raw payload template. Counter thresholds tolerate extra packets, so failures may be masked if noise grows beyond the expected slack.

Study notes: The packet-path assertions are stronger here than in the simpler ping tests: the script checks that encapsulated traffic actually exits the router-facing link and decapsulated replies exit the switch-facing link.
