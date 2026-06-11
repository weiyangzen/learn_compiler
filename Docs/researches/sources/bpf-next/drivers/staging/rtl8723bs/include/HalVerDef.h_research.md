# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/HalVerDef.h

Source group: `group-003348-be905d548318`
Grouped report: `Docs/researches/groups/group-003348-be905d548318_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/HalVerDef.h`
- Purpose: defines chip/version/vendor enums plus helper macros for inspecting `struct hal_version`.
- Important symbols: `enum hal_ic_type_e`, `enum hal_chip_type_e`, `enum hal_cut_version_e`, `enum hal_vendor_e`, `struct hal_version`, `IS_NORMAL_CHIP`, `IS_CHIP_VENDOR_*`.
- Dependencies/integration: `ReadChipVersion8723B` fills this structure and many runtime decisions inspect it.
- Risks/study notes: macros depend on `ROM_VERSION_MASK`, which is not defined here and must come from another included header.
