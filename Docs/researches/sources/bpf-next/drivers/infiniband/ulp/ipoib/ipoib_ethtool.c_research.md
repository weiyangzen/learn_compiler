# Research: sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_ethtool.c

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/ipoib/ipoib_ethtool.c`
- Purpose: provides ethtool visibility/control for IPoIB devices: driver info, RX CQ moderation, software stats export, and link speed reporting derived from IB port attributes.
- Important symbols/configuration: `ipoib_gstrings_stats[]` maps exported stat names to `rtnl_link_stats64` offsets; coalescing state is stored in `priv->ethtool`; `ib_speed_enum_to_int()` translates IB link speeds to ethtool units.
- Integration role: `ipoib_set_ethtool_ops()` is called from `ipoib_setup_common()`, making these ops part of every IPoIB netdev. `ipoib_set_coalesce()` applies moderation to `priv->recv_cq` via `rdma_set_cq_moderation()`.
- Dependencies: standard ethtool/netdev interfaces plus RDMA helpers `ib_get_device_fw_str()`, `ib_query_port()`, and width/speed enum conversion helpers.
- Risks/study notes: stats are read from legacy `dev->stats`, not from a custom 64-bit counter block. Link speed is inferred as `lane_speed * width`; if `ib_query_port()` or enum conversion fails, callers get `-EINVAL` or unknown speed.
