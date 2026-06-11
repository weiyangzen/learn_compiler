# Research: sources/bpf-next/net/ethtool/fec.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethtool/fec.c`
Purpose: netlink GET/SET handler for Forward Error Correction modes plus optional FEC statistics/history. Important symbols: `ethtool_fec_to_link_modes()`, `ethtool_link_modes_to_fecparam()`, `fec_prepare_data()`, `fec_put_stats()/fec_put_hist()`, `ethnl_set_fec()`, and `ethnl_fec_request_ops`. Dependencies/integration: bridges between legacy `ethtool_fecparam` bitmasks and link-mode bitsets, uses driver `get_fecparam`/`set_fecparam` and optional `get_fec_stats`, and reuses the global `link_mode_names` bitset namespace. Risks/study notes: setter rejects leftover non-FEC link-mode bits after translation and also rejects an empty requested FEC set; GET reports only the first active FEC mode bit found, so if a driver ever exposes multiple simultaneous active FEC bits this layer would collapse that state.
