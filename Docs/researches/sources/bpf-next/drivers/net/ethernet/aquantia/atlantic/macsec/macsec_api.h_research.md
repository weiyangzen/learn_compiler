# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/macsec_api.h

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/macsec_api.h`
Purpose/symbols: Public MACsec API declarations plus row-count/row-offset constants for all ingress/egress tables and counter/status operations.
Dependencies/integration: Header consumed by higher-level MACsec control code that wants typed access to LUT rows and MIB/status registers.
Risks/study notes: The row-count and offset constants are hardcoded hardware table geometry; callers must obey them because the implementation mostly validates only upper bounds, not semantic table usage.
