# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve.h

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve.h`
Purpose: central internal header for `gve`. It defines device constants, queue/resource structures, feature/state flags, queue-format abstraction, flow/RSS/PTP data, and cross-file function prototypes.

Important symbols/configuration:
- PCI/device constants: `PCI_VENDOR_ID_GOOGLE`, `PCI_DEV_ID_GVNIC`, BAR indices.
- Queue/ring sizing defaults:
  - `GVE_MIN_MSIX`, `GVE_DEFAULT_MIN_TX_RING_SIZE`, `GVE_DEFAULT_MIN_RX_RING_SIZE`
  - default RX buffer sizes and DQO-specific sizes
  - RSS sizes: `GVE_RSS_KEY_SIZE`, `GVE_RSS_INDIR_SIZE`
- Queue-format enum: `GVE_QUEUE_FORMAT_UNSPECIFIED`, `GVE_GQI_RDA_FORMAT`, `GVE_GQI_QPL_FORMAT`, `GVE_DQO_RDA_FORMAT`, `GVE_DQO_QPL_FORMAT`
- Large set of core structs:
  - RX side: `gve_rx_desc_queue`, `gve_rx_slot_page_info`, `gve_queue_page_list`, `gve_rx_data_queue`, DQO queue structs, `gve_rx_ring`
  - TX side: `gve_tx_buffer_state`, `gve_tx_fifo`, DQO pending packet structs, `gve_tx_ring`
  - notification/IRQ: `gve_notify_block`
  - config: `gve_rx_queue_config`, `gve_tx_queue_config`, `gve_qpl_config`
  - parser metadata: `gve_ptype`, `gve_ptype_lut`
  - flow steering: `gve_flow_spec`, `gve_flow_rule`, `gve_flow_rules_cache`
  - RSS/PTP: `gve_rss_config`, `gve_ptp`
  - global private state: `gve_priv`
- Bitflag enums and helpers for service task flags, state flags, and ethtool flags.
- Inline helpers for queue mapping, QPL IDs, queue-format checks, XDP capability checks, and clock presence.
- Extensive cross-file prototypes for TX, RX, reset, flow steering, RSS, PTP, and adminq interaction.

Dependencies:
- Linux DMA, ethtool, netdevice, XDP/XSK, PTP, page pool, PCI.
- Descriptor headers: `gve_desc.h`, `gve_desc_dqo.h`.

Integration role:
- This is the driver’s internal API and data-model hub.
- Encodes support for two datapath families: GQI and DQO, each with RDA or QPL memory models.
- `gve_priv` aggregates device resources, queues, admin queue state, stats, RSS/flow/PTP config, and workqueue state.

Risks:
- Very dense ABI surface; many members are mode-specific unions, so call sites must branch correctly on queue format.
- Cacheline annotations imply performance-sensitive layout.
- `gve_priv` combines fast-path, slow-path, config, DMA, and reset state; lock/ownership discipline matters.
- Helpers like `gve_supports_xdp_xmit()` are format-dependent and easy to misuse if queue format evolves.

Study notes:
- Start with `gve_priv`, `gve_rx_ring`, and `gve_tx_ring`; the rest of the file mostly exists to support those.
- The GQI/DQO split is the major architectural axis for the whole driver.
