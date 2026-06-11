# Research: sources/bpf-next/tools/testing/selftests/net/test_bridge_neigh_suppress.sh

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/test_bridge_neigh_suppress.sh`
- Purpose: shell regression suite for bridge/VXLAN neighbor suppression, including per-port and per-VLAN ARP/ND suppression and unicast ARP/NS cases.
- Important topology/config: host namespaces `h1`/`h2` connected to bridge namespaces `sw1`/`sw2`; `br0` carries VLANs 10 and 20, with VXLAN `vx0` using VLAN tunnel mappings `10010`/`10020`.
- Test structure: `neigh_suppress_arp*` and `neigh_suppress_ns*` verify suppression only after both FDB and SVI neighbor entries exist; `neigh_suppress_uc_arp*` and `neigh_suppress_uc_ns*` use `mausezahn` plus `tc` filters to verify unicast request/reply behavior; `neigh_vlan_suppress_*` tests interplay between port-wide and per-VLAN suppress knobs.
- Dependencies: `lib.sh`, root, `ip`, `bridge`, `tc`, `arping`, `ndisc6`, `jq`, `mausezahn`, and iproute2 support for `neigh_vlan_suppress`.
- Integration role: exercises bridge control-plane suppression logic against both IPv4 ARP and IPv6 Neighbor Discovery, using actual host stacks rather than synthetic packet-only checks.
- Risks/study notes: suppression decisions depend on multiple tables being populated consistently (FDB plus neighbor entry plus VLAN mapping); several pass conditions rely on tools’ exit codes (`arping`, `ndisc6`) and sampled packet counters, so timing or tool behavior changes could affect results.
