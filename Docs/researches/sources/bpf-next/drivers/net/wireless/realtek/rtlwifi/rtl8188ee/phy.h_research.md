# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/phy.h

Source group: `group-002863-c2788b5b38cc`
Grouped report: `Docs/researches/groups/group-002863-c2788b5b38cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/phy.h`
- Purpose: PHY constants, small helper structs/enums, and the exported API for `phy.c`.
- Important symbols/configuration: channel-switch command limits, IQK/LCK constants, TX power/EFUSE layout constants, `enum swchnlcmd_id`, `struct swchnlcmd`, `enum baseband_config_type`, antenna enums, `_ANT_DIV_TYPE`, and all public PHY function prototypes.
- Dependencies: shared by `phy.c`, `dm.c`, and `hw.c`; some constants mirror EEPROM/EFUSE layout and generated table expectations.
- Integration role: local ABI and constant catalog for PHY/radio control.
- Risks: duplicated `IQK_ADDA_REG_NUM` definition, `RT_CANNOT_IO(hw)` hardwired to `false`, several stale guard/name references to older chip families, and multiple typo-prone offset names.
- Study notes: use this header to decode the command mini-DSL used by channel switching and to understand the calibration-related array sizes in `phy.c`.
