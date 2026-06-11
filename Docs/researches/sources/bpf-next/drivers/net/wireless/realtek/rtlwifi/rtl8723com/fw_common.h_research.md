# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/fw_common.h

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/fw_common.h`
- Purpose: shared firmware-download constants, command IDs, version enums, and function prototypes for RTL8723-family code.
- Important symbols/config: register addresses `REG_SYS_FUNC_EN`, `REG_MCUFWDL`, `REG_RSV_CTRL`, `REG_HMETFR`; timeouts `FW_8723A_POLLING_TIMEOUT_COUNT`, `FW_8723B_POLLING_TIMEOUT_COUNT`; enum `version_8723e`; H2C command enum `rtl8723be_cmd`.
- Dependencies/integration: consumed by `fw_common.c` and chip-local firmware/H2C code.
- Risks/study notes: the H2C enum is RTL8723BE-specific despite living in common code, so shared users must avoid assuming uniform command semantics across 8723 variants.
