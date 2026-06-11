# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/reg.h

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/reg.h`
- Purpose: header for ath12k regulatory support types and entry points.
- Important symbols/config: timeout and frequency bounds, DFS-region/status enums, `struct ath12k_reg_rule`, `struct ath12k_reg_info` with full 2G/5G/6G rule storage, PHY bitmap flags for disabling HE/EHT, and exported functions for regdomain build/update/validation and work handlers.
- Dependencies/integration/risk notes: depends on Linux regulatory headers and WMI enums referenced through included ath12k headers. The main study value is the shape of `ath12k_reg_info`: it mirrors firmware regulatory payloads, including per-AP/client 6 GHz variants, so memory ownership and reset semantics in `reg.c` follow directly from this schema.
