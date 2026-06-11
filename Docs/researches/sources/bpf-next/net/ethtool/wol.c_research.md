# Research: sources/bpf-next/net/ethtool/wol.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/wol.c`
- Purpose: implements Wake-on-LAN GET/SET via ethtool netlink.
- Important symbols: `wol_prepare_data()`, `wol_fill_reply()`, `ethnl_set_wol()`, `ethnl_wol_request_ops`.
- Dependencies/integration: relies on `ethtool_ops->{get_wol,set_wol}`, bitset helpers for WoL modes, and `dev->ethtool->wol_enabled` bookkeeping.
- Risks/study notes: secure-on password is suppressed in notifications and shown only for non-notify GET requests when `WAKE_MAGICSECURE` is supported. SET first reads current state, then applies partial updates. Unsupported mode bits or password without `WAKE_MAGICSECURE` produce explicit extack errors.
