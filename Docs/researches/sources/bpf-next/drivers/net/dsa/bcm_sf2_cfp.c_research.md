# Research: sources/bpf-next/drivers/net/dsa/bcm_sf2_cfp.c

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/bcm_sf2_cfp.c`
- Purpose: implements SF2 CFP/rxnfc support, including ethtool classifier rule storage, IPv4/IPv6 TCAM programming, action/policer RAM programming, rule replay on resume, and CFP statistics export.
- Important symbols/config:
  `struct cfp_rule` mirrors user-installed rules in software.
  UDF layouts `udf_tcpip4_layout` and `udf_tcpip6_layout` define how packet fields are sliced into TCAM words.
  Main entry points are `bcm_sf2_get_rxnfc()`, `bcm_sf2_set_rxnfc()`, `bcm_sf2_cfp_rst()`, `bcm_sf2_cfp_resume()`, and the IPv4/IPv6 rule writers.
- Dependencies: ethtool flow-spec/rxnfc APIs, flow dissector helpers, DSA port/VLAN hooks, and the MMIO/register helpers from the SF2 core/header.
- Integration role: extends the base switch driver with hardware packet classification and per-rule counters while keeping a software mirror for lookups, deletes, and suspend/resume restoration.
- Risks:
  IPv6 rules consume two TCAM entries and use chaining; deletion and restore logic depends on `unique` bookkeeping being correct.
  Rule insertion may call `port_vlan_add()` as a side effect for VLAN-matched flows; classifier behavior is therefore coupled to VLAN egress setup.
  Stored software rules keep original flow specs, then `bcm_sf2_invert_masks()` is applied on readback; debugging rxnfc behavior requires remembering that mask representation flips.
- Study notes: the UDF slicing helpers are the core hardware-specific logic. For behavior, trace `bcm_sf2_cfp_rule_set() -> _rule_insert() -> ipv4/ipv6_rule_set()`.
