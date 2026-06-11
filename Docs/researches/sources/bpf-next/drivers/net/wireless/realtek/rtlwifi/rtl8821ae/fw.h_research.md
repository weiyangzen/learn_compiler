# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/fw.h

Source group: `group-002876-084c6f60f2c7`
Grouped report: `Docs/researches/groups/group-002876-084c6f60f2c7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/fw.h`
This header defines the firmware-facing ABI for the driver: image layout constants, H2C command IDs, firmware power-state bitfields, and byte-packing macros for command payloads.

Important symbols/configuration:
- Firmware layout/timing: `FW_8821AE_SIZE`, `FW_8821AE_START_ADDRESS`, `FW_8821AE_PAGE_SIZE`, `FW_8821AE_POLLING_TIMEOUT_COUNT`.
- Firmware-header detection: `IS_FW_HEADER_EXIST_8812()` and `IS_FW_HEADER_EXIST_8821()`.
- H2C payload lengths: `H2C_8821AE_*_LENGTH` / `_LEN`.
- Firmware PS state encoding: `FW_PS_*`, `FW_PWR_STATE_ACTIVE`, `FW_PWR_STATE_RF_OFF`, and helper macros like `FW_PS_STATE(x)`.
- `enum rtl8821a_h2c_cmd`: command namespace for reserved-page, media report, power mode, WoWLAN, AOAC, RSSI, and P2P commands.
- Byte-packing macros such as `SET_H2CCMD_PWRMODE_PARM_*`, `SET_H2CCMD_RSVDPAGE_LOC_*`, `SET_8812_H2CCMD_REMOTE_WAKECTRL_ENABLE`, and AOAC reserved-page location setters.

Dependencies:
- Pulls in `def.h` for shared definitions and assumes access to helpers like `u8p_replace_bits`, `BIT`, and `GENMASK`.

Integration role:
- Centralizes firmware protocol details so `fw.c` can build commands without open-coded bit arithmetic.
- Also exposes the public firmware-control API used by other driver modules.

Risks:
- Macro setters operate on raw byte pointers with no type/size validation.
- Duplicate definitions are visible (`FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` appear twice), which can hide maintenance mistakes.
- `H2C_8821AE_P2P_PS_OFFLOAD = 024` is octal C syntax; numerically valid, but easy to misread.

Study notes:
- Treat this as the protocol map for `fw.c`.
- The most valuable reading path is: command enum -> payload length -> corresponding `SET_*` macros -> caller in `fw.c`.
