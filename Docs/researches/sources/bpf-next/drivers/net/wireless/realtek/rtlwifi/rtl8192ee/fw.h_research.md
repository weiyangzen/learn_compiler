# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/fw.h

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/fw.h`
- Purpose: firmware protocol definitions for RTL8192EE.
- Important symbols/config: firmware size/page constants, H2C command lengths and IDs, RPWM/firmware power-state bits, `enum rtl8192e_h2c_cmd`, and macros for encoding power-mode, reserved-page, and media-status H2C payloads.
- Dependencies: used by `fw.c` and any caller building firmware commands.
- Integration role: ABI surface between host code and RTL8192EE firmware.
- Risks: there are visible maintainability hazards here. `FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` are defined twice. `H2C_92E_P2P_PS_OFFLOAD = 024` is an octal literal, which is legal C but easy to misread. `SET_H2CCMD_MSRRPT_PARM_MACID` and `_MACID_END` use `__ph2ccmd` instead of `__cmd`, which looks like a latent macro typo.
- Study notes: this file is best read as a protocol header, not driver logic. Pair each macro family with the corresponding builder in `fw.c`.
