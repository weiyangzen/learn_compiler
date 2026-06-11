# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ethtool.c

Source group: `group-002567-ec43e42d25d7`
Grouped report: `Docs/researches/groups/group-002567-ec43e42d25d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ethtool.c`
- Purpose: IPoIB-specific ethtool glue layered over the common mlx5e ethtool helpers, plus InfiniBand link-speed translation logic.
- Important symbols: `mlx5i_ethtool_ops` and `mlx5i_pkey_ethtool_ops`. Most handlers just forward to `mlx5e_ethtool_*`. The unique logic is in `mlx5i_get_link_ksettings()` and the PTYS width/rate conversion helpers.
- Dependencies: IPoIB private accessors from `ipoib.h`, common Ethernet helpers from `en/fs_ethtool.h`, and IB port query API `mlx5_query_ib_port_oper`.
- Integration role: exposes stats, ring/channel/coalesce/TS info, flow steering configuration, firmware flashing, and link settings on RDMA netdevices backed by mlx5 IPoIB.
- Risks: `mlx5i_set_channels()` forbids channel-count changes when sub-interfaces exist. `mlx5i_set_rxnfc()` explicitly rejects `ETHER_FLOW` rules, reflecting that IPoIB RX flow steering differs from Ethernet expectations. Link speed reporting depends on width/rate enums being recognized; unknown values become `SPEED_UNKNOWN`.
- Study notes: most behavior is inherited from mlx5e; the IPoIB-specific value here is the policy restrictions and IB speed calculation.
