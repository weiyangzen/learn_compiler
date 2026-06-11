# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_aggr.h

Source group: `group-002826-c0e05dbf3392`
Grouped report: `Docs/researches/groups/group-002826-c0e05dbf3392_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/11n_aggr.h`
- Purpose: minimal header for 11n aggregation constants and entry points.
- Important symbols/config: `PKT_TYPE_AMSDU`, `MIN_NUM_AMSDU`, plus prototypes for aggregate/deaggregate functions.
- Integration role: exposes the TX aggregation and RX deaggregation boundary to the rest of the driver.
- Dependencies: `mwifiex_private`, `mwifiex_ra_list_tbl`, and skb handling from other modules.
- Risks/study notes: small but ABI-relevant inside the driver, since packet-type values must match firmware RX/TX descriptors and reorder logic.
