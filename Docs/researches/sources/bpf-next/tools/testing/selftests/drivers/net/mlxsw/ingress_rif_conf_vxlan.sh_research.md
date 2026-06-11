# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_vxlan.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_vxlan.sh`
- Purpose: validates routing after VXLAN decapsulation and the ordering of VNI->FID mapping versus RIF creation.
- Key symbols/config: bridge `br1` plus `vx4001`, VRF `vrf-green`, SVI `vlan10`, and transient `vlan4001` RIF created by `vlan_rif_add()`. `payload_get()` crafts VXLAN inner IPv4 traffic aimed at `$h1`.
- Dependencies/integration: depends on bridge/VXLAN helpers, devlink RIF occupancy, Mausezahn, and tc egress checking on `$swp1`.
- Risks/study notes: `rp_filter` is disabled globally because decap/routing would otherwise be rejected. This file is a dense example of overlay-decapsulation feeding L3 offload.
