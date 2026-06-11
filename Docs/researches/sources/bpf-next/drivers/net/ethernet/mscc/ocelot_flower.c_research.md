# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_flower.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_flower.c`
- Purpose: parses TC flower rules into Ocelot VCAP/PSFP hardware filters, including action validation, chain/block mapping, and filter add/delete/stats paths.
- Important symbols/config: chain encoding is UAPI via `VCAP_BLOCK`, `VCAP_LOOKUP`, `VCAP_IS1_CHAIN()`, `VCAP_IS2_CHAIN()`, and `OCELOT_PSFP_CHAIN`; dummy filters represent mandatory skeleton GOTOs; lookup/PAG are derived from chain number.
- Dependencies/integration: depends on `ocelot_vcap_filter` infrastructure, policer validation (`ocelot_policer_validate`), optional PSFP ops in `ocelot->ops`, and TC flow dissector/action APIs.
- Behavior: action parser enforces block-specific capabilities (`DROP/TRAP/POLICE/REDIRECT/MIRROR` mainly in IS2, VLAN pop/priority in IS1, VLAN push/mangle in ES0, gate/police in PSFP), records `goto_target`, and validates legal chain transitions; key parser supports a narrow set of dissector keys and rejects many unsupported combinations.
- Risks/study notes: IPv6 address matching is explicitly unsupported; ES0 VLAN rewrite needs a full VLAN key so `ocelot_flower_patch_es0_vlan_modify()` can convert absolute VID to delta; shared filters are allowed only for ingress by expanding `ingress_port_mask`, while ES0 sharing is rejected.
