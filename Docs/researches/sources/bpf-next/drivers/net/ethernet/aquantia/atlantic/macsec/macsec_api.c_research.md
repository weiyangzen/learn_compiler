# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/macsec_api.c

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/macsec/macsec_api.c`
Purpose/symbols: Full MACsec programming API that acquires the MDIO semaphore, reads/writes ingress/egress LUT rows, packs/unpacks all visible MACsec record types, reads per-SA/SC/common counters, and clears counter/expiry state.
Dependencies/integration: Depends on `macsec_struct.h` schemas, ingress/egress register headers, PHY/MDIO helpers, and the Atlantic global MDIO semaphore; this is the concrete control plane for MACsec tables.
Risks/study notes: The file is dominated by manual bit packing/unpacking, so packer/schema drift is the main hazard; comments note HHD/EUR access quirks and odd-row read workarounds, but the implementation applies workarounds generically and write helpers do not verify writes beyond the always-success `aq_mss_mdio_write()` wrapper.
