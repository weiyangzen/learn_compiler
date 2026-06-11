# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_filters.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_filters.h`
- Purpose: public interface for Atlantic RX filtering management.
- Important symbols: `enum aq_rx_filter_type`, `struct aq_rx_filter`, and helpers for add/delete/query/reapply/clear plus VLAN updates.
- Integration role: bridges ethtool and netdev VLAN code to the filtering implementation.
- Study notes: the exported surface separates logical rule bookkeeping from hardware callback details.
