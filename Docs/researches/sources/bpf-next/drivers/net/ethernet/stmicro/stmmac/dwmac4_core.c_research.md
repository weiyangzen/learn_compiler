# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_core.c

Source group: `group-002654-6e1b1a7b4bdb`
Grouped report: `Docs/researches/groups/group-002654-6e1b1a7b4bdb_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac4_core.c`
- Implements DWMAC4/4.10/5.10 MAC-side callbacks: PCS init, core init, queue enable/prio/routing, MTL scheduler programming, CBS shaping, filter programming, flow control, PMT, EEE/LPI, IRQ handling, debug extraction, ARP offload, source-address insertion, and L3/L4 filter programming.
- Integration is the central modern MAC backend: `dwmac4_ops`, `dwmac410_ops`, and `dwmac510_ops` differ mainly by helper choice and 5.x extras (`dwmac5_*`). Risks/study notes: unicast slot clearing writes all the way to `GMAC_MAX_PERFECT_ADDRESSES` rather than `hw->unicast_filter_entries`; promiscuous mode interacts specially with VLAN-fail queueing through `GMAC_RXQ_CTRL4`.
