# Research: sources/bpf-next/drivers/net/ethernet/emulex/benet/be.h

Source group: `group-002445-99b2d084d476`
Grouped report: `Docs/researches/groups/group-002445-99b2d084d476_research.md`

## `sources/bpf-next/drivers/net/ethernet/emulex/benet/be.h`
- Purpose: central internal header for the `be2net` driver family, defining device IDs, limits, queue abstractions, stats/state structures, feature flags, helper macros, and exported internal prototypes.
- Important symbols/config:
  - Identity/constants: `DRV_NAME`, vendor/device IDs, MTU/GSO limits, queue lengths, max queue/vector counts, RSS table sizes.
  - Core abstractions: `struct be_dma_mem`, `struct be_queue_info`, `struct be_eq_obj`, `struct be_tx_obj`, `struct be_rx_obj`, `struct be_adapter`.
  - Statistics/state: `struct be_tx_stats`, `struct be_rx_stats`, `struct be_drv_stats`, `struct be_error_recovery`, `struct rss_info`, `struct phy_info`.
  - Ring helpers: `MODULO()`, `index_adv()`, `queue_head_node()`, `queue_tail_node()`, `queue_*_inc()`.
  - Feature encoding: `BE_WRB_F_*` macros and `struct be_wrb_params`.
  - Family selection macros: `lancer_chip()`, `skyhawk_chip()`, `BE3_chip()`, `BE2_chip()`, `BEx_chip()`.
  - Error-state helpers: `be_check_error()`, `be_set_error()`, `be_clear_error()`.
- Dependencies: Linux PCI/net headers, hwmon, workqueues, firmware, cpumasks, VLAN/IP/TCP/IPv6 headers, and local headers `be_hw.h` and `be_roce.h`.
- Integration role: acts as the shared ABI among `be_main.c`, `be_cmds.c`, `be_ethtool.c`, and `be_roce.c`. It encodes queue geometry, hardware-family capability gates, and the driver-wide adapter object used across control/data paths.
- Risks:
  - `struct be_adapter` is very large and highly stateful; concurrency boundaries are spread across mutexes, spinlocks, delayed work, NAPI, and MSI-X objects.
  - Many limits are compile-time fixed (`MAX_*`, `*_Q_LEN`), so array-backed objects depend on careful bounds negotiation with firmware/resources.
  - Feature/chip macros depend on Kconfig booleans; mismatched assumptions across translation units would be subtle.
  - `MODULO()` requires power-of-two limits and enforces this with `BUG_ON`; misuse is fatal.
- Study notes: start with `struct be_adapter`, then follow queue-related structs. The visible header shows a mature multi-ASIC driver architecture: firmware mailbox, MSI-X/NAPI scaling, SR-IOV/VFs, RoCE integration, hwmon, RSS, VXLAN offloads, and structured error recovery.
