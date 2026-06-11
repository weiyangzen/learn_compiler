# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ixgbevf.h

Source group: `group-002524-c82ee57f3ed2`
Grouped report: `Docs/researches/groups/group-002524-c82ee57f3ed2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbevf/ixgbevf.h`
- Purpose: primary internal header for the VF driver, defining queue/ring/adapter data structures, feature flags, helper macros, and cross-file function prototypes.
- Important symbols/configuration: `struct ixgbevf_tx_buffer`, `ixgbevf_rx_buffer`, `ixgbevf_ring`, `ixgbevf_q_vector`, and `ixgbevf_adapter` form the core runtime model; queue counts are capped by `IXGBE_VF_MAX_*`; buffer sizing helpers `ixgbevf_rx_bufsz`, `ixgbevf_rx_pg_order`, and ring-state bit helpers drive RX allocation behavior; XDP support is embedded via `xdp_prog`, `xdp_ring[]`, and `xdp_rxq_info`; adapter feature bits include PF-advertised IPsec and ESX mailbox support plus private `LEGACY_RX`; config-guarded IPsec prototypes/stubs hide the optional feature.
- Dependencies: pulls in kernel networking, DMA, timer, and XDP headers plus local `vf.h` and `ipsec.h`.
- Integration role: shared contract across all VF source files. It ties together hardware abstraction (`struct ixgbe_hw`), netdev state, queue resources, RSS storage, mailbox locking, service work, XDP, and optional IPsec.
- Risks: many hot-path invariants are encoded as bit flags and inline helpers rather than types; queue array sizes and `num_*_queues` must stay consistent with runtime allocation; the adapter struct is large and conditionally compiled around `CONFIG_XFRM`, so layout assumptions outside this file would be brittle.
- Study notes: start here before reading VF sources. The struct layouts explain most later code, especially how stats, XDP, IPsec, and resource-management functions interrelate.
