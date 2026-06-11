# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-ethtool.c

Source group: `group-002450-87eda60c6db1`
Grouped report: `Docs/researches/groups/group-002450-87eda60c6db1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-ethtool.c`
- Purpose: ethtool control/statistics layer for the DPAA2 Ethernet netdev.
- Important symbols: `dpaa2_ethtool_stats` and `dpaa2_ethtool_extras` define exported counter order; `dpaa2_eth_get_ethtool_stats` aggregates MC stats, per-CPU driver stats, per-channel stats, instantaneous FQ/BP counts, and MAC stats; `dpaa2_eth_update_cls_rule` plus the `prep_*_rule` helpers implement ethtool RX flow classification programming.
- Dependencies/configuration: depends on `dpaa2-eth.h` helpers for class-key offsets/sizes and on MAC helpers for phylink-facing ethtool ops and MAC statistics. Classification programming uses `dpni_add_fs_entry/remove_fs_entry` and respects whether key masking is supported.
- Integration role: maps driver capabilities into user-visible knobs: pause params, hash fields, coalescing, timestamp info, copybreak tunable, channels, and RX classifier rules. It also exposes hardware/driver/queue/buffer stats in a combined ethtool view.
- Risks: the stats array ordering must stay synchronized with DPNI statistics page layout; non-masking FS mode only supports one effective key shape at a time, enforced via `priv->rx_cls_fields`; rule parsing only supports a limited subset of ethtool flow types and rejects unsupported masks/fields.
- Study notes: if researching user control surface, start here after the header. The `prep_*_rule` helpers show exactly which header fields the driver can offload and how they map into the DPAA2 classifier key.
