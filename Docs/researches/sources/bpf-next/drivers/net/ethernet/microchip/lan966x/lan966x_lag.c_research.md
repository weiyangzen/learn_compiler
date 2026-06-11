# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_lag.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_lag.c`
- Purpose and symbols: offload support for bonding/LAG. It computes bond masks, updates logical port IDs and aggregation PGIDs, handles join/leave, validates hash mode consistency, tracks active lower ports, and proxies bridge upper/lower notifier actions to member ports.
- Integration, risks, study notes: depends on switchdev, bonding notifier data, MAC-table migration helpers, and PGID programming. The aggregation PGID algorithm uses “first physical port” as LAG identity, so studying `lan966x_lag_first_port` and `lan966x_lag_get_mask` is key to understanding all replacement/removal behavior.
