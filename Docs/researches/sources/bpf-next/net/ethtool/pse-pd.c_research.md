# Research: sources/bpf-next/net/ethtool/pse-pd.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/pse-pd.c`
- Purpose: implements ethtool netlink GET/SET support for PSE/PD state, plus a multicast notification helper for PSE events.
- Important symbols: `pse_prepare_data()`, `pse_reply_size()`, `pse_fill_reply()`, `ethnl_set_pse()`, `ethnl_pse_request_ops`, `ethnl_pse_send_ntf()`. Reply state lives in `struct pse_reply_data` with `struct ethtool_pse_control_status`.
- Dependencies/integration: depends on PHY resolution via `ethnl_req_get_phydev()`, generic ethtool netlink helpers from `common.h`/`netlink.h`, and PSE core callbacks such as `pse_ethtool_get_status()`, `pse_ethtool_set_prio()`, `pse_ethtool_set_pw_limit()`, `pse_ethtool_set_config()`.
- Risks/study notes: GET zeroes `status` before driver fill, then selectively serializes only positive/nonzero fields. `c33_pw_limit_ranges` is heap-backed and explicitly freed in `pse_cleanup_data()`. SET validation is capability-driven (`pse_has_podl()`, `pse_has_c33()`), so feature exposure is entirely backend-dependent.
