# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/fw.h

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/fw.h`
- Purpose: firmware container constants, IE IDs, feature IDs, and firmware helper declarations.
- Important symbols:
  - `ATH12K_FW_API2_FILE`, `ATH12K_FIRMWARE_MAGIC`;
  - `enum ath12k_fw_ie_type` for firmware container entries;
  - `enum ath12k_fw_features`, currently `MULTI_QRTR_ID` and `MLO`.
- Dependencies: none beyond normal include usage.
- Integration role: shared firmware metadata contract for boot-time parser and users of feature probing.
- Risks: enum ordering is feature-bit ABI; changing it would break bitmap interpretation.
- Study notes: feature support is explicitly guarded by `fw_features_valid`, so absent feature IE means “unknown/unsupported”.
