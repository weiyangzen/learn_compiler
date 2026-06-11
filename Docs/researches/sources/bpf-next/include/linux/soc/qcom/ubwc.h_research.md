# Research: sources/bpf-next/include/linux/soc/qcom/ubwc.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/ubwc.h`
- Purpose: Qualcomm UBWC configuration data structure and convenience helpers.
- Important symbols: `struct qcom_ubwc_cfg_data`, UBWC version constants, `qcom_ubwc_config_get_data()`, and inline helpers for mode selection, minimum access length, macrotile mode, bank spread, and swizzle flags.
- Dependencies/integration: active getter depends on `CONFIG_QCOM_UBWC_CONFIG`; config carries encoder/decoder versions and layout controls used by graphics/display/media blocks.
- Risks/study notes: `qcom_ubwc_get_ubwc_mode()` treats UBWC 1.0 specially and logs an error on inconsistent swizzle state, showing the struct can describe impossible combinations.
