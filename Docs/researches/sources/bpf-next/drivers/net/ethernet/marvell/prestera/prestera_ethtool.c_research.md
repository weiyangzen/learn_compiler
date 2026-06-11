# Research: sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_ethtool.c

Source group: `group-002543-3a4bcb7703a1`
Grouped report: `Docs/researches/groups/group-002543-3a4bcb7703a1_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/prestera/prestera_ethtool.c`
- Purpose: implements `ethtool_ops` for Prestera ports, covering driver info, link mode negotiation, FEC, stats, and autoneg restart.
- Important symbols/config: large static mapping tables `port_link_modes`, `port_fec_caps`, and `port_types` translate Prestera-specific mode enums to ethtool bitmaps and port/FEC semantics; `prestera_cnt_name` exposes hardware stats names derived from `struct prestera_port_stats`.
- Dependencies: core netdevice/ethtool APIs, `prestera_hw_*` getters/setters, `prestera_port_autoneg_set()`, `prestera_port_cfg_mac_read/write()`, and optional `phylink` passthrough when `port->phy_link` exists.
- Integration role: provides userspace management for port PHY/MAC configuration; it is attached in `prestera_main.c` as `dev->ethtool_ops = &prestera_ethtool_ops`.
- Risks: link mode/type translation is table-driven and can silently go stale if Prestera enums change; some setters mutate cached port state before/around hardware calls; unsupported combinations are rejected with mixed `-EINVAL`/`-EOPNOTSUPP`; remote capability fetch logs warnings but otherwise continues.
- Study notes: SFP/phylink ports bypass most custom logic; integral PHY ports use Prestera-specific PHY mode APIs. FEC setting is forbidden while autoneg is enabled.
