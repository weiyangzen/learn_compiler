# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/MSS_Ingress_registers.h

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/MSS_Ingress_registers.h`
Purpose/symbols: Ingress MACsec register addresses plus 16-bit control/LUT register layouts for pre/post-security tables and counters.
Dependencies/integration: Used by `macsec_api.c` to address ingress LUTs and control/counter reset registers through MDIO.
Risks/study notes: Same layout caveat as the egress header; the documented LUT selector meanings are the main study aid for understanding the table IDs used in pack/unpack helpers.
