# Research: sources/bpf-next/drivers/net/ethernet/cadence/macb_main.c

Source group: `group-002422-78c8d685ddb1`
Grouped report: `Docs/researches/groups/group-002422-78c8d685ddb1_research.md`

## `sources/bpf-next/drivers/net/ethernet/cadence/macb_main.c`
- Main Cadence MACB/GEM platform driver implementing probe/remove, DMA rings, TX/RX paths, phylink integration, ethtool, WoL, PM, hardware offloads, RX flow steering, and TAPRIO/ENST offload.
- Core structure:
  - Probe/init path: `macb_probe()` maps MMIO, enables clocks, detects GEM/native I/O/queue count, sets capabilities, allocates netdev, initializes per-SoC config, creates MDIO/phylink, and registers the netdev.
  - Runtime open/close: `macb_open()` allocates rings/buffers, initializes HW, powers PHY, connects phylink, and optionally starts PTP; `macb_close()` unwinds that state.
  - Variant split: MACB vs GEM behavior is abstracted via `bp->macbgem_ops` and many `caps` checks. AT91 EMAC has a separate older transmit/receive path (`at91ether_*`).
- Important symbols and subsystems:
  - Ring/descriptor helpers: `macb_dma_desc_get_size`, `macb_tx_desc`, `macb_rx_desc`, `macb_set_addr`, `macb_get_addr`.
  - RX/TX data paths: `macb_start_xmit`, `macb_tx_map`, `macb_tx_complete`, `gem_rx`, `macb_rx`, `gem_rx_refill`.
  - Interrupt/NAPI: `macb_interrupt`, `macb_rx_poll`, `macb_tx_poll`, `macb_tx_error_task`, `macb_hresp_error_task`.
  - Link management: phylink PCS ops (`macb_pcs_*`, `macb_usx_pcs_*`) and MAC ops (`macb_mac_config`, `macb_mac_link_up/down`).
  - Feature controls: checksum offload, LSO/UFO, RX NTUPLE filters, EEE/LPI, WoL, HW timestamp hooks, and TAPRIO/ENST via `macb_setup_tc`.
  - Platform specialization: `struct macb_config` tables and `macb_dt_ids[]` define SoC quirks, clocks, max TX length, jumbo limits, and init callbacks.
- Dependencies:
  - Uses phylink, MDIO/phylib, runtime PM, DMA API, NAPI, ethtool, TC TAPRIO offload, optional PTP hooks from `macb_ptp.c`, and device-tree matching.
  - Relies on `macb.h` for all register/capability/descriptor definitions.
- Integration role:
  - This is the actual netdev driver for platform devices named `"macb"`.
  - `macb_pci.c` reuses it by registering a synthetic platform device with fixed-rate clocks and PCI resources.
  - `macb_ptp.c` plugs into it through `struct macb_ptp_info` and descriptor timestamp helpers.
- Risks:
  - Concurrency is nontrivial: TX uses both `bp->lock` and per-queue `tx_ptr_lock`, plus NAPI, workqueues, IRQ context, and PM transitions.
  - Descriptor layout is feature-dependent (`DMA64`, PTP DMA extension), so index/address math errors would be subtle.
  - Feature gating mixes Kconfig, runtime capability bits, DT properties, and hardware design config registers.
  - Resume/suspend paths preserve selective state (`USRIO`, screening registers) and reconstruct rings; that area is easy to regress.
  - TAPRIO offload only supports one queue per gate mask entry and assumes ENST hardware semantics; validation is present but hardware-specific constraints remain tight.
- Study notes:
  - Read in layers: probe/init, queue/ring helpers, TX path, RX path, interrupt/NAPI, phylink, ethtool/features, PM.
  - For GEM-specific work, follow `macb_configure_caps()` and `macb_init_dflt()`; those functions decide most feature surfaces.
  - For old MACB/EMAC behavior, isolate `at91ether_*` and non-GEM `mog_*` ops so the newer GEM path does not get conflated with legacy logic.
