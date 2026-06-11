# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_klv_helpers.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_klv_helpers.h`
Purpose: public KLV helper declarations plus packing macros. Important symbols: `PREP_GUC_KLV`, `PREP_GUC_KLV_CONST`, `MAKE_GUC_KLV_KEY`, `MAKE_GUC_KLV_LEN`, `PREP_GUC_KLV_TAG`. Dependencies/integration: depends on `FIELD_PREP*` users and token concatenation helpers from included headers; this is convenience glue for ABI-defined key/len constants. Risks/study notes: these macros assume key/len constants are already defined and bit-compatible with `GUC_KLV_0_*` masks.
