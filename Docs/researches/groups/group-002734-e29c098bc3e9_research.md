## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hw.c`
Purpose: SoC-specific hardware description and dispatch layer for `ath11k`. It binds each chipset family to an `ath11k_hw_ops` vtable, WMI target resource defaults, REO/TCL behavior, RX descriptor parsers, CE pipe layouts, IRQ/ring masks, register address maps, HAL buffer-manager mappings, and SAR capabilities.

Important symbols/configuration:
- `ath11k_init_wmi_config_qca6390()` and `ath11k_init_wmi_config_ipq8074()` populate `target_resource_config` from `ab->hw_params`, `ab->target_caps`, `ab->num_radios`, and `ab->dev_flags`. Notable toggles are raw-vs-native decap, peer/tid sizing by radio topology, TWT/EMA counts, and `WMI_RSRC_CFG_FLAG1_*` bits.
- Per-family RX descriptor accessors (`ath11k_hw_{ipq8074,qcn9074,wcn6855}_rx_desc_*`) abstract layout differences in `struct hal_rx_desc`. They read TLV fields with `FIELD_GET()` and explicit endianness conversion, and expose common metadata such as first/last MSDU, decap/encryption type, seq/tid/peer id, payload pointer, and attention block.
- `ath11k_hw_{ipq8074,wcn6855,ipq5018}_reo_setup()` programs REO aging thresholds, fragment destination ring, and hash-to-destination-ring routing via MMIO helpers `ath11k_hif_read32/write32`.
- `ipq8074_ops`, `ipq6018_ops`, `qca6390_ops`, `qcn9074_ops`, `wcn6855_ops`, `wcn6750_ops`, `ipq5018_ops` are the main integration points consumed through `hw_params->hw_ops`.
- Static data tables carry ABI-relevant configuration: `ath11k_hw_ring_mask_*`, `ath11k_target_ce_config_wlan_*`, `ath11k_target_service_to_ce_map_wlan_*`, `*_regs`, `ath11k_hw_hal_params_*`, `ath11k_ce_ie_addr_*`, `ath11k_ce_remap_ipq5018`, and `ath11k_hw_sar_capa_wcn6855`.

Dependencies:
- Linux helpers/macros: `FIELD_PREP`, `FIELD_GET`, `BIT`, `test_bit`, `smp_processor_id`, `skb_get_hash`, endian helpers.
- Local driver contracts from `core.h`, `ce.h`, `hif.h`, `hal.h`, `hw.h`; nearly every constant here comes from HAL/WMI/CE definitions declared elsewhere.
- Runtime state comes from `struct ath11k_base`, `struct ath11k_hw_params`, `struct hal_rx_desc`, `struct hal_rx_mpdu_info`, and firmware-facing CE/WMI structs.

Integration role:
- This file is the per-chip “truth table” for how generic ath11k code talks to hardware and firmware.
- The ops tables let upper layers parse RX/TX metadata without branching on SoC everywhere.
- CE/service maps and register tables are effectively firmware/host interface definitions; changing them affects startup sequencing, ring ownership, and interrupt routing.
- Ring selector functions influence TX ordering behavior: most families use CPU-based selection, while `wcn6750` uses flow hash to reduce same-flow reordering.

Risks:
- Descriptor accessor families are repetitive and layout-sensitive; mixing the wrong ops table with a device would silently misparse packet metadata.
- REO ring hash programming differs by chip width/placement; off-by-one or wrong register choice would break reorder delivery or fragment routing.
- Some ops reuse implementations across families for “similar” hardware; this is efficient but fragile if later silicon diverges.
- CE/service tables are firmware ABI data, so edits must preserve exact pipe semantics and terminator layout.
- `wcn6750_ops` uses `ath11k_hw_ipq8074_mpdu_info_get_peerid()` despite QCN9074-style RX descriptor helpers; this may be intentional, but it is a spot to verify against HAL layout definitions.

Study notes:
- Read this file together with `hal.h` to map each accessor to concrete bitfields.
- The fastest way to understand a chipset path is: `*_ops` -> `*_regs` -> `*_ring_mask` -> `*_target_ce_config`/`*_service_to_ce_map`.
- IPQ5018 is mostly a QCN9074-like profile with custom CE/remap/REO details; WCN6855/WCN6750 are the main examples of mobile variants with different register layouts and REO misc control usage.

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
