# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/egress_vid_classification.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/egress_vid_classification.sh`
- Purpose: verifies post-routing egress VLAN classification and ordering of `{Port,VID}->FID` versus `{RIF,Port}->VID` programming.
- Key symbols/config: `bridge_rif_add()` uses `devlink_resource_occ_get rifs` to assert a RIF allocation. `port_vid_map_rif()` and `rif_port_vid_map()` differ only in whether the bridge RIF or the `swp1.10` mapping is created first.
- Dependencies/integration: uses VRFs, bridge/VLAN subinterfaces, tc egress checking on `$swp1`, and `devlink_lib.sh`.
- Risks/study notes: the test avoids a first software-forwarded packet by preinstalling neighbors. It is a good targeted study of ordering-dependent hardware programming.
