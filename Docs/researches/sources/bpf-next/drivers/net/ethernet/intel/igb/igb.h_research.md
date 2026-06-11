# Research: sources/bpf-next/drivers/net/ethernet/intel/igb/igb.h

Source group: `group-002514-2e94854208a2`
Grouped report: `Docs/researches/groups/group-002514-2e94854208a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igb/igb.h`
- Purpose: main driver-private header defining adapter/ring/vector state, queue sizing defaults, feature flags, helper inlines, and cross-file function declarations.
- Important symbols:
  - Core structs: `igb_adapter`, `igb_ring`, `igb_q_vector`, `igb_tx_buffer`, `igb_rx_buffer`, `vf_data_storage`, `igb_nfc_filter`, `igb_mac_addr`.
  - Tunables/constants: descriptor defaults/min/max, queue limits, RSS table size, XDP flags, PTP constants, NVM version masks.
  - Helpers: `igb_rx_bufsz`, `igb_rx_pg_order`, `igb_desc_unused`, `igb_xdp_ring_update_tail`, thin wrappers around `hw->phy.ops.*`.
- Dependencies:
  - Pulls in `e1000_mac.h`, `e1000_82575.h`, Linux netdev/PTP/PCI/I2C/XDP headers.
  - Many fields mirror types defined in other headers (`e1000_hw`, `e1000_hw_stats`, `e1000_info`).
- Integration role:
  - Central shared state definition for almost all `.c` files in the driver.
  - Encodes how interrupt vectors own RX/TX ring containers and how ethtool/XDP/PTP/filtering features are represented in software.
- Risks:
  - `igb_adapter` is large and multi-domain; concurrency is managed by assorted spinlocks, bitflags, and `u64_stats_sync`, so misuse is easy.
  - Several macros depend on local identifiers (`hw`, `adapter`) and can hide side effects.
  - Queue-related arrays are fixed-size (`16`) while runtime counts vary; boundary discipline matters.
- Study notes:
  - The RX padding helpers show careful interaction between frame size, page size, and skb overhead.
  - `vf_mac_filter` and `igb_nfc_filter` hint at multiple hardware steering paths: RAR/MAC filters and ethtool ntuple classification.
