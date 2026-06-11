# Research: sources/bpf-next/net/ethtool/rings.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/rings.c`
- Purpose: exposes ring parameter query/update through ethtool netlink, including newer kernel ring settings such as RX buffer length, TCP data split, CQE size, push mode, and HDS threshold.
- Important symbols: `rings_prepare_data()`, `rings_fill_reply()`, `ethnl_set_rings_validate()`, `ethnl_set_rings()`, `ethnl_rings_request_ops`. State is split between legacy `struct ethtool_ringparam` and `struct kernel_ethtool_ringparam`.
- Dependencies/integration: uses `dev->ethtool_ops->{get,set}_ringparam`, `supported_ring_params` feature bits, XDP check `dev_xdp_sb_prog_count()`, and device config staging via `dev->cfg` / `dev->cfg_pending`.
- Risks/study notes: SET path enforces multiple cross-feature invariants, especially around `tcp_data_split` vs single-buffer XDP and memory-provider mode. Size checks compare requested values against driver-reported maxima before calling `set_ringparam()`. Reply emission always includes boolean push flags, but other attributes are conditional.
