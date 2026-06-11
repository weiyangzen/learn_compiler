## `sources/bpf-next/drivers/net/ethernet/cadence/Kconfig`
- Defines the Cadence Ethernet driver menu and three build-time knobs: `NET_VENDOR_CADENCE`, `MACB`, `MACB_USE_HWSTAMP`, and `MACB_PCI`.
- `MACB` is the core Cadence MACB/GEM driver gate. It depends on `HAS_DMA`, `COMMON_CLK`, and `PTP_1588_CLOCK_OPTIONAL`, and selects `PHYLINK` and `CRC32`, which matches the driver’s phylink integration and software FCS handling paths.
- `MACB_USE_HWSTAMP` is a narrower PTP/timestamping switch layered on top of `MACB`; it requires `PTP_1588_CLOCK` and defaults to `y`. This matters because `macb_ptp.c` is only built when this is enabled.
- `MACB_PCI` builds the PCI wrapper module around the same core MACB implementation; it depends on both `MACB` and `PCI`.
- Integration role: this file controls whether the Cadence platform driver, optional PTP support, and optional PCI wrapper are present in the kernel image.
- Risk/study note: timestamp support is split across two config levels. `MACB` can build without full PTP support, but code paths in headers use `IS_ENABLED(CONFIG_MACB_USE_HWSTAMP)`, so feature availability is partly compile-time and partly runtime-capability-based.

## `sources/bpf-next/drivers/net/ethernet/cadence/Makefile`
- Builds `macb.o` from `macb_main.o` and conditionally `macb_ptp.o` when `CONFIG_MACB_USE_HWSTAMP=y`.
- Exposes two final modules/objects: `macb.o` for the main platform driver and `macb_pci.o` for the PCI wrapper.
- Integration role: confirms the code split. `macb_main.c` is always the core, `macb_ptp.c` is a feature augmentation, and `macb_pci.c` is a transport wrapper.
- Risk/study note: PTP support is compiled into the same `macb` object rather than a separate loadable dependency, so ABI/layout in `macb.h` must stay consistent across both build variants.

## `sources/bpf-next/drivers/net/ethernet/cadence/macb.h`
- Central hardware/driver contract header for MACB/GEM. It defines register offsets, bitfields, descriptor layouts, stats tables, capability flags, driver-private structs, and PTP helper declarations.
- Important symbols:
  - Register maps: `MACB_*` and `GEM_*` offsets cover control/status, DMA, PCS/USXGMII, screening/filtering, ENST/TAPRIO, and PTP TSU registers.
  - Bitfield helpers: `MACB_BIT/BF/BFEXT/BFINS` and `GEM_*` equivalents are the main register encoding API used throughout the driver.
  - Capability flags: `MACB_CAPS_*` drive almost all runtime specialization, including GEM vs MACB, 64-bit DMA, DMA PTP, QBV/TAPRIO, EEE, PCS, queue disable, and USRIO quirks.
  - Core state: `struct macb` owns MMIO accessors, queues, rings, clocks, phylink state, PTP state, WoL, RX flow steering state, PM state, and per-platform config.
  - Per-queue state: `struct macb_queue` contains ring pointers, NAPI instances, IRQ register mapping, and per-queue stats.
  - PTP interface: `struct macb_ptp_info` abstracts platform-specific TSU rate/max adjustment/timestamp ops; compile-time stubs exist when `CONFIG_MACB_USE_HWSTAMP` is off.
  - Statistics metadata: `gem_statistics[]` and `queue_statistics[]` define exported ethtool stat naming and mapping.
- Dependencies: pulls in kernel clock, phylink, PTP, timestamping, PHY, interrupt, and workqueue headers. It is tightly coupled to `macb_main.c` and `macb_ptp.c`.
- Integration role: this file is the shared ABI between the core driver, the optional PTP implementation, and the PCI wrapper’s platform data.
- Risks:
  - Heavy macro/bitfield dependence makes register misuse easy; many fields overlap by block/type, so GEM/MACB confusion is a real hazard.
  - `struct macb` is large and capability-driven; feature interactions depend on both Kconfig and runtime `caps`, increasing state-space complexity.
  - Static stats tables in a header mean rebuild coupling and potential duplication concerns if included unusually, though here usage appears intended.
- Study notes:
  - Start with `struct macb`, `struct macb_queue`, `struct macb_config`, and `struct macb_ptp_info`.
  - Then trace capability gates: `macb_is_gem()`, `gem_has_ptp()`, `macb_dma64()`, `macb_dma_ptp()`.
  - ENST/TAPRIO support is visible here via queue ENST register fields and conversion helpers.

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

## `sources/bpf-next/drivers/net/ethernet/cadence/macb_pci.c`
- Thin PCI wrapper that exposes a Cadence GEM PCI device as a platform device consumed by the core `"macb"` platform driver.
- Important symbols:
  - `PCI_DEVICE_ID_CDNS_MACB` is the only supported PCI ID.
  - `macb_probe()` enables the PCI device, sets bus mastering, constructs memory/IRQ resources, registers fixed-rate `pclk`/`hclk`, and registers a platform device named `"macb"`.
  - `macb_remove()` unregisters the platform device and fixed-rate clocks.
- Dependencies: PCI core, platform device core, common clock framework, and the platform-side `struct macb_platform_data` from `macb.h`.
- Integration role: avoids duplicating the MACB/GEM data path by adapting PCI enumeration into the platform-driver model expected by `macb_main.c`.
- Risks:
  - Only `pclk` and `hclk` are provided; no `tx_clk`, `rx_clk`, or `tsu_clk`, so the platform driver must tolerate those being absent.
  - Resource construction assumes BAR0 MMIO and IRQ vector 0; no variant logic is visible here.
  - Fixed clock unregister order depends on successful platform-device creation and stored platdata lifetime.
- Study note: this file is mostly glue; the actual behavior remains in `macb_main.c`.

## `sources/bpf-next/drivers/net/ethernet/cadence/macb_ptp.c`
- Implements GEM hardware timestamping and PTP clock support using the TSU registers and timestamp-extended DMA descriptors.
- Important symbols:
  - Descriptor accessor: `macb_ptp_desc()` computes the timestamp extension position based on 32/64-bit DMA layout.
  - PHC operations: `gem_tsu_get_time`, `gem_tsu_set_time`, `gem_ptp_adjfine`, `gem_ptp_adjtime`, backed by `gem_ptp_caps_template`.
  - Timer setup: `gem_ptp_init_timer`, `gem_ptp_init_tsu`, `gem_ptp_clear_timer`.
  - DMA timestamp extraction: `gem_hw_timestamp`, `gem_ptp_rxstamp`, `gem_ptp_txstamp`.
  - Netdev-facing control: `gem_get_hwtst`, `gem_set_hwtst`, and one-step Sync control via `gem_ptp_set_one_step_sync`.
- Dependencies: PTP core, timestamping APIs, DMA memory ordering, and the core driver state in `struct macb`.
- Integration role:
  - Built only when `CONFIG_MACB_USE_HWSTAMP` is enabled.
  - Registered from `macb_main.c` through `gem_ptp_info` when runtime capabilities indicate TSU/PTP support.
  - Supplies both PHC registration and packet timestamp handling for TX/RX completion paths.
- Risks:
  - Timestamp seconds reconstruction is partial-width and relies on current TSU state for upper bits; rollover logic is delicate.
  - TSU register writes are not atomic, so locking and write ordering are critical.
  - `gem_set_hwtst()` supports only a subset of Linux timestamp filter modes and normalizes several requests to broader hardware modes.
- Study notes:
  - Pair this file with `macb_dma_ptp()`/`gem_has_ptp()` in `macb.h` and the TX/RX completion calls in `macb_main.c`.
  - The most important hardware constraint is that timestamp fields live in extended descriptors, so PTP is coupled to ring layout, not just TSU registers.

## `sources/bpf-next/drivers/net/ethernet/calxeda/Kconfig`
- Defines a single driver option: `NET_CALXEDA_XGMAC`.
- Configuration depends on `HAS_IOMEM` and `ARCH_HIGHBANK || COMPILE_TEST`, and selects `CRC32`.
- Integration role: gates building the Calxeda XGMAC Ethernet driver on the intended architecture or compile-test coverage.
- Risk/study note: only the config stub is visible here; the actual `xgmac` implementation is not included in this work item, so no code-path analysis is possible beyond the build contract.

## `sources/bpf-next/drivers/net/ethernet/calxeda/Makefile`
- Simple build rule: `obj-$(CONFIG_NET_CALXEDA_XGMAC) += xgmac.o`.
- Integration role: ties the `NET_CALXEDA_XGMAC` Kconfig symbol to the `xgmac.o` object.
- Study note: implementation details for `xgmac.o` are outside the provided subset, so this file only confirms module/object naming and build linkage.
