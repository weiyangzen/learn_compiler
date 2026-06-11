# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/def.h

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/def.h`
- Purpose: capability/rate/chip-definition header for the separate RTL8821AE/RTL8812AE driver family.
- Important symbols/config: rate codes `MGN_*`, chip-version parsing macros, board/RF/power enums, queue-select enum `rtl_desc_qsel`, and `struct h2c_cmd_8821ae`. It also defines VHT data subchannel enums and chip-ID masks.
- Dependencies/integration: not directly referenced by the visible RTL8723BE files, but it shows the broader rtlwifi convention for rate IDs, queue selectors, chip-version decoding, and H2C command packaging.
- Risks/study notes: this is a sibling-family header, so shared-looking names should not be assumed binary-compatible with RTL8723BE. Its presence is mainly useful for comparative study, not direct integration with the 8723BE path shown above.
