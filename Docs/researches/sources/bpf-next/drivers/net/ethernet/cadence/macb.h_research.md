# Research: sources/bpf-next/drivers/net/ethernet/cadence/macb.h

Source group: `group-002422-78c8d685ddb1`
Grouped report: `Docs/researches/groups/group-002422-78c8d685ddb1_research.md`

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
