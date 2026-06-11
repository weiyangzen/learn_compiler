# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/fw.h

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/fw.h`
- Purpose: firmware/H2C protocol definitions and packing macros for the BE driver.
- Important symbols: firmware image size/address constants; RPWM/LPS state macros; `enum rtl8723b_h2c_cmd`; H2C field setters such as `SET_H2CCMD_PWRMODE_PARM_*`, `SET_H2CCMD_MSRRPT_PARM_*`, `SET_H2CCMD_RSVDPAGE_LOC_*`; public FW helper prototypes.
- Dependencies: kernel bit helpers, byte bitfield helpers like `u8p_replace_bits()`, and the corresponding implementation in `fw.c`.
- Integration role: this is the driver-side encoding layer for firmware mailbox messages.
- Risks/study notes:
  - `FW_PWR_STATE_ACTIVE` and `FW_PWR_STATE_RF_OFF` are defined twice identically; harmless in practice but a maintenance smell.
  - H2C setter macros write raw bytes into caller-provided buffers, so buffer-length discipline in callers matters.
