# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_klv_thresholds_set.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_klv_thresholds_set.h`
Purpose: generated mapping helpers for the tracked VF-threshold KLV set. Important symbols: `MAKE_GUC_KLV_VF_CFG_THRESHOLD_KEY/LEN`, `xe_guc_klv_threshold_key_to_index()`, and `xe_guc_klv_threshold_index_to_key()`. Dependencies/integration: expands the threshold master list from `xe_guc_klv_thresholds_set_types.h` against ABI KLV names from `abi/guc_klvs_abi.h`. Risks/study notes: this avoids duplicated switch tables; any change to the threshold master list automatically affects both enum order and key mapping.
