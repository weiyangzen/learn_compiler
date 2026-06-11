# Research: sources/bpf-next/drivers/net/ethernet/brocade/bna/bnad_ethtool.c

Source group: `group-002421-b4a61ee73c9e`
Grouped report: `Docs/researches/groups/group-002421-b4a61ee73c9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/brocade/bna/bnad_ethtool.c`
- Purpose: ethtool support for link settings, coalescing, ring sizes, pause frames, statistics, EEPROM/flash access, and driver info.
- Important symbols/configuration:
  - Static stat-string tables and per-object string generators (`bnad_get_txf_strings`, `bnad_get_rxf_strings`, etc.).
  - Coalescing handlers toggle DIM via `BNAD_CF_DIM_ENABLED` and update hardware timers through BNA helpers.
  - Ringparam setters destroy/recreate Rx/Tx objects when queue depths change.
  - EEPROM/flash helpers use BFA flash APIs and partition lookup by offset.
  - `bnad_ethtool_ops` wires the feature set into netdev.
- Dependencies:
  - Linux ethtool API, netdev helpers, completion primitives, BFA flash/IOC/CEE management calls.
  - Depends on stats layout in `struct bfi_enet_stats` and on BNA rid bitmaps (`bna_tx_rid_mask`, `bna_rx_rid_mask`).
- Integration role:
  - User-space management surface for tuning queue depth and interrupt moderation, observing detailed per-queue/hardware counters, and updating firmware/flash partitions.
  - Coordinates with `bnad.c` lifecycle helpers to safely reconfigure live queues.
- Risks:
  - Ring-size changes are disruptive: queues are torn down and rebuilt, then MAC/VLAN/multicast state is restored manually.
  - Stats string/count generation must stay exactly aligned with the actual fill order; otherwise ethtool output becomes inconsistent.
  - Flash update paths trust partition discovery and firmware callbacks; misuse can brick or desynchronize device firmware.
- Study notes:
  - `bnad_get_ethtool_stats()` is the clearest map of how software stats, hardware stats, and per-queue counters are combined.
  - `bnad_set_coalesce()` shows the interaction between manual coalescing settings and adaptive DIM mode.
