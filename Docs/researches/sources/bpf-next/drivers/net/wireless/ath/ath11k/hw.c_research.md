# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hw.c

Source group: `group-002734-e29c098bc3e9`
Grouped report: `Docs/researches/groups/group-002734-e29c098bc3e9_research.md`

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
