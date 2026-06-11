# Research: sources/bpf-next/net/ethtool/pause.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/pause.c`
- Purpose: generic-netlink GET/SET support for pause parameters and optional pause statistics, including MM-aware stat source selection.
- Important symbols: `pause_parse_request()` accepts optional `ETHTOOL_A_PAUSE_STATS_SRC` only when `ETHTOOL_FLAG_STATS` is set. `pause_prepare_data()` fetches pause params and optional stats. `pause_put_stats()` serializes stats. `ethnl_set_pause()` mutates `autoneg`, `rx_pause`, and `tx_pause`.
- Dependencies: `get_pauseparam`, optional `get_pause_stats`, and `__ethtool_dev_mm_supported()` when the user requests eMAC/pMAC-specific stats.
- Integration role: standard ethnl request-op implementation with both GET and SET and notification `ETHTOOL_MSG_PAUSE_NTF`.
- Risks: stat source validation depends on MAC Merge support; unsupported MM devices reject eMAC/pMAC stat requests. Set path does not expose per-field validation beyond what driver `set_pauseparam()` enforces.
- Study notes: concise example of parsing a non-header request attribute into request-local state and using that state only during reply preparation.
