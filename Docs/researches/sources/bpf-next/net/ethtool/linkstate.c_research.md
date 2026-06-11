# Research: sources/bpf-next/net/ethtool/linkstate.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/linkstate.c`
- Purpose: generic-netlink GET handler for dynamic link state, including carrier, SQI/SQI max, optional extended link state/substate, and optional link statistics.
- Important symbols: `linkstate_get_sqi()` / `_max()` query PHY driver callbacks under `phydev->lock`; `linkstate_prepare_data()` gathers link state, optional ext-state, and optional stats; `linkstate_sqi_valid()` decides whether SQI attributes are emitted.
- Dependencies: PHY core (`phy_device`, `phy_ethtool_get_link_ext_stats()`), `__ethtool_get_link()`, and driver callbacks `get_link_ext_state` / `get_link_ext_stats`.
- Integration role: read-only netlink endpoint for operational status reporting. It supports optional PHY selection via the PHY-aware request header policy.
- Risks: SQI errors are filtered so only “critical” negatives abort; `-EOPNOTSUPP` and `-ENETDOWN` are silently treated as absent data. Consumers must not assume all attributes are present even when linkstate reply succeeds.
- Study notes: this file shows how ethnl combines device-level and PHY-level data in one reply and conditionally includes stats only when `ETHTOOL_FLAG_STATS` is requested.
