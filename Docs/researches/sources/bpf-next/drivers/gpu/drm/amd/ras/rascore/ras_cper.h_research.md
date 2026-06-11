# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cper.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cper.h`
Purpose: CPER ABI/layout header defining GUIDs, enums, packed record/section structures, and size/offset helpers. Important symbols: `struct cper_section_hdr`, `struct cper_section_descriptor`, `struct cper_section_runtime`, `struct ras_cper_fatal_record`, `RAS_*_OFFSET`; dependencies are kernel fixed-width types and consumers in `ras_cper.c`; risks: packed structs make this ABI-sensitive, and within the visible subset `RAS_SEC_DESC_LEN`/`RAS_*_SEC_LEN` use undeclared type names (`cper_sec_desc`, `cper_sec_crashdump_*`, `cper_sec_nonstd_err`), so this header is internally inconsistent unless aliases exist elsewhere.
