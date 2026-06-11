# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/fw.h

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/fw.h`
- Purpose: firmware/H2C constants, power-state bit definitions, H2C command IDs, and helper setters for building firmware command payloads.
- Important symbols/configuration: firmware size/layout constants, `IS_FW_HEADER_EXIST`, H2C payload lengths, firmware PS state bit macros (`FW_PS_*`), `enum rtl8188e_h2c_cmd`, `pagenum_128()`, and inline setters for H2C power-mode fields.
- Dependencies: consumed directly by `fw.c` and by `hw.c` when setting H2C-related `HW_VAR_*`.
- Integration role: this is the protocol definition layer between driver code and RTL8188EE firmware.
- Risks: there are visible maintainability issues. `FW_PWR_STATE_ACTIVE` / `FW_PWR_STATE_RF_OFF` are defined twice; `H2C_88E_P2P_PS_OFFLOAD = 024` is an octal literal in a mostly-hex enum and is easy to misread; include guard still says `RTL92C`.
- Study notes: read this header first when decoding any H2C buffer in `fw.c`; most payload layouts are “write raw bytes into a 1- to 5-byte array, then send.”
