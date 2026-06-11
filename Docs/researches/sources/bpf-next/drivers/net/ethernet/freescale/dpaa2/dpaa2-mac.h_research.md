# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-mac.h

Source group: `group-002450-87eda60c6db1`
Grouped report: `Docs/researches/groups/group-002450-87eda60c6db1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-mac.h`
- Purpose: public header for the DPMAC helper library.
- Important symbols: `struct dpaa2_mac` stores MC object state, phylink state, interface mode, PCS/SerDes handles, and preallocated stats DMA buffers; `dpaa2_mac_is_type_phy()` is the key predicate used by callers to decide whether phylink owns link management.
- Dependencies: pulls in OF/phylink headers plus DPMAC control headers.
- Integration role: defines the cross-file interface consumed by `dpaa2-eth.c` and `dpaa2-switch-ethtool.c` for MAC lifecycle and statistics.
- Risks: callers assume `dpaa2_mac_is_type_phy()` semantics for locking and carrier handling; the header exposes multiple stats buffer members, so implementation and callers must stay consistent on which feature gates populate them.
- Study notes: small but important. It is the cleanest summary of what the MAC library owns versus what the main Ethernet driver owns.
