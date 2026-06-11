# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/MSS_Egress_registers.h

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/MSS_Egress_registers.h`
Purpose/symbols: Egress MACsec register addresses plus 16-bit union/bitfield views for control and LUT address/control registers.
Dependencies/integration: Consumed by `macsec_api.c` when issuing MDIO-based MACsec register and LUT transactions.
Risks/study notes: The union/bitfield layout is part of the programming ABI and assumes compiler bit ordering for 16-bit words; comments also document LUT selector values that the API code relies on numerically.
