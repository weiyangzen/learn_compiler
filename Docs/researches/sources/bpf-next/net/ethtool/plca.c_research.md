# Research: sources/bpf-next/net/ethtool/plca.c

Source group: `group-004059-949fef87abe9`
Grouped report: `Docs/researches/groups/group-004059-949fef87abe9_research.md`

## `sources/bpf-next/net/ethtool/plca.c`
- Purpose: generic-netlink GET/SET support for PLCA PHY configuration and GET support for PLCA status.
- Important symbols: GET cfg path uses `plca_get_cfg_prepare_data()` / `_fill_reply()`. SET path uses `plca_update_sint()` and `ethnl_set_plca()`. Status GET uses `plca_get_status_prepare_data()` / `_fill_reply()`. Policies constrain node IDs/counts and timers.
- Dependencies: global `ethtool_phy_ops` with `get_plca_cfg`, `set_plca_cfg`, and `get_plca_status`; PHY resolution through `ethnl_req_get_phydev()`.
- Integration role: per-PHY configuration/status endpoint for PLCA-capable PHYs, with `ETHTOOL_MSG_PLCA_NTF` as the configuration change notification.
- Risks: the file encodes “unset” by pre-filling signed integer fields with `0xff`; correctness depends on PHY PLCA structs using negative values as unspecified sentinels. There is no explicit `set_validate`; unsupported operations are rejected inside the set function.
- Study notes: notable for using the global `ethtool_phy_ops` rather than per-netdev `ethtool_ops`. The request is still anchored to a netdev so the PHY can be selected from topology.
