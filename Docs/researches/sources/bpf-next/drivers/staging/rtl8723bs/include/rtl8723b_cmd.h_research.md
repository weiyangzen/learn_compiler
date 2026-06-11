# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_cmd.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_cmd.h`
- Purpose/role: 8723B firmware H2C command namespace and bitfield-pack macros. Key items are the `H2C_8723B_*` command IDs, per-command setters like `SET_8723B_H2CCMD_PWRMODE_PARM_*`, and exported firmware-control helpers such as `rtl8723b_set_FwPwrMode_cmd`, `rtl8723b_set_FwMacIdConfig_cmd`, `rtl8723b_download_rsvd_page`, `FillH2CCmd8723B`.
- Risks/study: these macros define on-wire firmware command layout, so byte/bit positions are ABI with the embedded firmware. Keep LE packing helpers and command lengths aligned with actual firmware expectations.
