# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_mc_ul.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_bridge_1q_mc_ul.sh`
Purpose: Multicast-underlay VXLAN selftest for VLAN-aware 802.1q bridging, covering IPv4 and IPv6 multicast groups, multicast routing integration, FDB-based multicast resolution, and RX/TX asymmetry cases.

Important symbols/configuration: Parameterizes `VXPORT`, IPv4 group `GROUP4`, IPv6 group `GROUP6`, and multicast-router device `IPMR`. Uses many `adf_*` helpers and `defer`, suggesting a richer automation layer from `lib.sh`. `switch_create` sets up a bridge with local multicast-capable VTEPs and dummy interfaces (`lo10`, `Xlo10`) used to force deterministic multicast route selection. `adf_install_*` helpers program multicast routes through `mc_cli` for `(S,G)`, `(*,G)`, RX-only, and separate TX/RX device cases. Tests compare packet capture counts on `h2`/`h3` or use pings to validate forwarding results.

Dependencies: `lib.sh`, `mc_cli`, `ip`, `tc`, `$MZ`, and the `adf_*`/`defer` abstractions.

Integration role: Specialized regression for VXLAN multicast flooding when replication is driven by kernel multicast routing rather than static remote lists.

Risks: Heavy dependence on external multicast control helpers and deferred cleanup semantics. The script mixes IPv4 and IPv6 multicast forwarding models, and correctness sometimes depends on carefully steering FIB lookup via dummy devices or explicit local-table multicast routes.

Study notes: The key distinction is between ordinary multicast group-based VXLAN and `mcroute` mode, where replication is resolved through multicast routing state or FDB `via` metadata rather than per-device static remote endpoints.
