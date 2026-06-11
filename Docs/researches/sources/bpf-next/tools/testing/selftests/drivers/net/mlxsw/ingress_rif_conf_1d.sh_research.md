# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_1d.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_1d.sh`
- Purpose: tests ingress routing over an 802.1D bridge and whether RIF creation order affects hardware forwarding.
- Key symbols/config: `bridge_rif_add()` tracks RIF resource occupancy; `port_vid_map_rif()` and `rif_port_vid_map()` exercise “mapping first” vs “RIF first”.
- Dependencies/integration: VRF/bridge/VLAN setup from shared libs, `tc` egress check on `$swp3`, and `devlink_resource_occ_get`.
- Risks/study notes: this is the ingress-side counterpart to the egress-VID classification test. It deliberately suppresses auto IPv6 link-local generation on the bridge to control when the RIF exists.
