# Research: sources/bpf-next/include/linux/soc/qcom/socinfo.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/socinfo.h`
- Purpose: layout and helpers for Qualcomm SMEM socinfo data.
- Important symbols: SMEM item ID, string lengths, version helpers `SOCINFO_MAJOR/MINOR/VERSION`, giant packed-ish `struct socinfo` with version-extended trailing fields, feature-code enum/macros, and product-code macros.
- Dependencies/integration: consumers read this shared structure from SMEM item `SMEM_HW_SW_BUILD_ID` and interpret fields based on `fmt` version.
- Risks/study notes: the struct is version-accumulative rather than tagged unions, so readers must gate field access by format version elsewhere. Feature/product code macros define encoded values but not validation.
