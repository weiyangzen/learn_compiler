# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/cfr.h

Source group: `group-002729-2ac2fc84fba6`
Grouped report: `Docs/researches/groups/group-002729-2ac2fc84fba6_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/cfr.h`
- Purpose: CFR feature ABI and state definitions.
- Important symbols/config: capture ring constants (`ATH11K_CFR_NUM_*`), limits (`ATH11K_MAX_CFR_ENABLED_CLIENTS`, `CFR_MAX_LUT_ENTRIES`), relay header magic/version fields, DMA-header bitfields (`CFIR_DMA_HDR_INFO*`), `struct ath11k_cfr_peer_tx_param`, packed metadata/header structs exported to userspace, LUT/unassociated-peer tables, and `struct ath11k_cfr`.
- Dependencies: Direct-buffer ring definitions and WMI enums/types; many APIs are compiled away under `CONFIG_ATH11K_CFR`.
- Integration role: Provides both runtime state embedded in `struct ath11k` and the wire/layout contracts used by `cfr.c`, DBR handling, and WMI event parsing.
- Risks: Packed metadata/header layout is effectively userspace-visible output; silent format changes would break consumers. The config stubs under `#else` return success/no-op, so callers must not assume CFR actually exists unless both Kconfig and runtime capability are present.
- Study notes: The header clearly separates three domains: firmware event input, exported capture file format, and internal correlation/LUT state.
