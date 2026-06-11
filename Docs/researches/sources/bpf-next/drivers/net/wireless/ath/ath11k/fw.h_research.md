# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/fw.h

Source group: `group-002732-67f8b37f42f5`
Grouped report: `Docs/researches/groups/group-002732-67f8b37f42f5_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/fw.h`
- Purpose: firmware packaging constants and minimal firmware lifecycle API.
- Important symbols/configuration: `ATH11K_FW_API2_FILE`, `ATH11K_FIRMWARE_MAGIC`, `enum ath11k_fw_ie_type` (timestamp, features, AMSS, M3), and placeholder `enum ath11k_fw_features` with only `ATH11K_FW_FEATURE_COUNT`.
- Integration role: defines the wire/container contract consumed by `fw.c`.
- Dependencies: none beyond standard include guards; concrete storage lives in core structures.
- Risks: feature enum currently has no named bits, so expanding firmware feature support requires synchronized parser/users.
- Study notes: read together with `fw.c`; this header is the schema definition.
