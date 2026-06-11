# Research: sources/bpf-next/include/net/vxlan.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/vxlan.h`

- Purpose: internal VXLAN/VXLAN-GBP/VXLAN-GPE definitions, device/socket structures, flags, and helper routines for offload validation, VNI encoding, and control-plane integration.
- Important symbols/configuration: wire structs `vxlanhdr`, `vxlanhdr_gbp`, `vxlanhdr_gpe`; flags such as `VXLAN_HF_VNI`, `VXLAN_HF_GBP`, `VXLAN_HF_NP`; runtime structs `vxlan_sock`, `vxlan_rdst`, `vxlan_config`, `vxlan_dev`, VNI stats/group structs; many `VXLAN_F_*` feature flags and allowed/shareable flag masks.
- Dependencies: UDP tunnel infrastructure, metadata dst, switchdev, rtnetlink, nexthop, IPv4/IPv6 helpers, RCU, rhashtables, per-cpu stats.
- Integration role: defines both data-plane parsing/building helpers (`vxlan_hdr()`, `vxlan_vni()`, `vxlan_compute_rco()`, `vxlan_build_gbp_hdr()`) and control-plane object layout used by the VXLAN driver and offload/switchdev interactions.
- Risks/study notes: endianness-specific VNI helpers are easy to misuse; feature gating in `vxlan_features_check()` is strict and disables checksum/GSO offloads on malformed encapsulation layout; many socket-sharing rules depend on exact receive-path flag equality; GPE has a restricted allowed-flag set.
