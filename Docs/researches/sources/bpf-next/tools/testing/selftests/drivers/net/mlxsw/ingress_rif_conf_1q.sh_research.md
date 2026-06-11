# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_1q.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/ingress_rif_conf_1q.sh`
- Purpose: analogous ingress RIF ordering test for 802.1Q bridge/SVI configuration.
- Key symbols/config: `vid_map_rif()` adds bridge VID membership before the bridge VLAN RIF; `rif_vid_map()` notes that 802.1Q cannot truly create a second VID->FID map, so it instead validates adding a port after the RIF exists.
- Dependencies/integration: same shared bridge/VRF/devlink/tc stack as the 1D version.
- Risks/study notes: the comments are important here because the second scenario is intentionally weaker than the 1D equivalent.
