# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ethtool.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ethtool.c`
- Purpose: exposes ring sizing and IRQ coalescing controls through ethtool, backed by the controller RAM layout model.
- Important symbols/config: `mcp251xfd_ring_get/set_ringparam()`, `mcp251xfd_ring_get/set_coalesce()`, and `mcp251xfd_ethtool_init()`.
- Dependencies/integration: relies on `can_ram_get_layout()` and the global `mcp251xfd_ram_config`; updates `priv->rx_obj_num`, `priv->tx->obj_num`, and coalescing thresholds later consumed by ring allocation/init.
- Risks/study notes: changes are rejected with `-EBUSY` if they would alter active ring/coalescing state while the netdev is running; FD/non-FD mode affects valid RAM layouts.
