# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_fwif.h

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_fwif.h`
Purpose: core GuC firmware interface ABI definitions used across submission, logging, policy programming, page-fault handling, and engine telemetry. Important symbols/configuration: control dword bitfields (`GUC_CTL_*`), scheduler policies (`struct guc_policies`), ADS/system-info structs, engine usage/activity structs, page-fault and access-counter descriptors, and numerous bit masks/shifts for packing/unpacking H2G/G2H messages. Dependencies/integration: included widely by GuC-facing code; it is the canonical software view of the firmware binary interface. Risks/study notes: this is ABI-critical packed layout code, so field ordering, widths, and `__packed` annotations are non-negotiable; many later modules assume exact numeric correspondence between these bitfields and their own enums.
