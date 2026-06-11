# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hw.h

Source group: `group-002734-e29c098bc3e9`
Grouped report: `Docs/researches/groups/group-002734-e29c098bc3e9_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hw.h`
Purpose: Public hardware-abstraction header for ath11k. It defines target sizing macros, hardware capability/configuration structs, the `ath11k_hw_ops` interface, firmware IE metadata, register-layout struct definitions, and extern declarations for SoC-specific tables implemented in `hw.c`.

Important symbols/configuration:
- Target resource macros derive firmware provisioning numbers from `ab->hw_params`, including `TARGET_NUM_VDEVS`, `TARGET_NUM_PEERS_*`, `TARGET_NUM_TIDS`, timeout constants, offload limits, multicast sizing, descriptor counts, and beacon/EMA-related limits.
- `struct ath11k_hw_ring_mask` describes per-IRQ-group ring ownership bitmasks for TX, RX, REO status, RXDMA, etc.
- `struct ath11k_hw_tcl2wbm_rbm_map` and `struct ath11k_hw_hal_params` describe HAL buffer-manager routing and TX ring count.
- `struct ath11k_hw_params` is the central per-chip descriptor. It aggregates firmware file info, ops table, CE config, service maps, register map, monitor/suspend/regdb/SAR/CFR capabilities, SRAM dump window, ring sizes, and many chip behavior flags.
- `struct ath11k_hw_ops` is the polymorphic contract: pdev/mac mapping, WMI init, mesh TX enable, RX descriptor parsing, REO setup, MPDU peer-id extraction, and TCL ring selection.
- `struct ath11k_hw_regs` is a packed register-address catalog for TCL/REO/WBM/CE/PCIe-related MMIO offsets.
- Inline wrappers `ath11k_hw_get_mac_from_pdev_id()`, `ath11k_hw_mac_id_to_pdev_id()`, and `ath11k_hw_mac_id_to_srng_id()` centralize null-safe dispatch through `hw_ops`.

Dependencies:
- Includes `hal.h` and `wmi.h`; types like `enum hal_rx_buf_return_buf_manager`, `struct target_resource_config`, `struct hal_rx_mpdu_info`, and SAR types come from those headers or transitive Linux wireless headers.
- Forward declarations avoid pulling full definitions for `struct ath11k_base`, `struct hal_rx_desc`, `struct hal_tcl_data_cmd`, and `struct sk_buff`.

Integration role:
- This header is the contract shared between generic ath11k code and chip-specific tables in `hw.c`.
- `ath11k_hw_params` likely acts as the per-device registration record selected during probe; every later path depends on these pointers and flags.
- The extern declarations make `hw.c`’s data tables linkable from probe, CE, HAL, and WMI setup code.

Risks:
- `struct ath11k_hw_params` is large and capability-heavy; adding fields without carefully initializing every chip profile can create subtle defaults bugs.
- Target sizing macros encode firmware assumptions; mismatches with firmware limits can cause allocation/protocol failures rather than compile errors.
- `ath11K_HW_RATECODE_CCK_SHORT_PREAM_MASK` has an unusual capitalized `K` in `ATH11k`; likely harmless if used consistently, but easy to miss in reviews.
- Inline wrappers default to `0` when an op is absent, so missing function pointers can degrade behavior silently.

Study notes:
- Treat `ath11k_hw_ops` plus `ath11k_hw_params` as the main abstraction boundary for the driver.
- The file is mostly declarative; understanding runtime behavior requires pairing each field/extern with its concrete instance in `hw.c`.
- The firmware IE enums and `ath11k_bd_ie_type_str()` show that board and regdb blobs are parsed as typed IE containers, which is useful context when tracing firmware/board-data loading.
