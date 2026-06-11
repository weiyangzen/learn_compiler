# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/fw_common.h

Source group: `group-002864-a5fd2c254301`
Grouped report: `Docs/researches/groups/group-002864-a5fd2c254301_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192c/fw_common.h`
- Purpose: firmware/H2C constants, version macros, packet-location setters, and public declarations for the shared firmware helpers.
- Important symbols: firmware sizing/polling constants, chip-version classifiers (`IS_NORMAL_CHIP`, `IS_92C_SERIAL`, `IS_81XXC_VENDOR_UMC_B_CUT`), `pagenum_128`, and `SET_H2CCMD_*` macros.
- Dependencies/integration: included by DM/common HAL code that needs firmware download or command submission.
- Risks/study notes: most command “setters” are raw byte writes with no validation, so callers must provide exact lengths and layouts. Version macros encode family knowledge compactly but make control flow harder to audit.
