# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1d.sh`
Purpose: IPv4 selftest for classic 802.1d bridge mode VXLAN flooding, unicast forwarding, TTL/TOS/ECN encapsulation and decapsulation, config reapply behavior, and dynamic MAC learning.

Important symbols/configuration: `VXPORT` is parameterized and exported. `switch_create` builds `br1` with one local VTEP `vx1` and static all-zero FDB flood entries to two remote VTEPs. `ns_init_common` creates remote bridges with `vx2` and a host behind `w2`. Test helpers include `vxlan_flood_test`, `vxlan_fdb_add_del`, `vxlan_ping_test`, `vxlan_encapped_ping_do`, and `test_learning`. `reapply_config` detaches `vx1`, removes routes, then reattaches and reinstalls FDB state to test offload-sensitive sequencing.

Dependencies: `lib.sh`, `ip`, `bridge`, `tc`, `ethtool`-style stats helpers from `lib.sh`, and `$MZ` for crafted traffic.

Integration role: Broad behavioral regression suite for one-VNI bridge VXLAN underlaying two remote endpoints, including hardware/software-path-sensitive counting logic.

Risks: Counter logic is subtle; `skip_sw`/`skip_hw` fallback exists specifically to avoid double counting or missed flooded packets. Learning tests depend on timing (`sleep`, 60-second ageing). `reapply_config` includes long sleeps and assumes route/FDB propagation settles predictably.

Study notes: This is the densest VXLAN script in the set. The ECN decap path is validated by injecting hand-built UDP/VXLAN frames, not by ordinary ping traffic, so it directly probes kernel decapsulation rules and error accounting.
