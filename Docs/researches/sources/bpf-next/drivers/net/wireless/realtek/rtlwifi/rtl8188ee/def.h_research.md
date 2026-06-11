# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/def.h

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8188ee/def.h`
- Purpose: 8188EE/92C-family chip-definition header with bit encodings, descriptor queue selectors, and a few small data structs.
- Important symbols/configuration: chip-version masks and getters (`GET_CVID_*`, `IS_*` macros); queue selectors `enum rtl_desc_qsel`; hardware rate enum `rtl_desc92c_rate`; loopback/RF/power/interface enums; `struct phy_sts_cck_8192s_t` and `struct h2c_cmd_8192c`.
- Dependencies: `BIT()` macros and descriptor/rate conventions used by chip-specific TX/RX/firmware code.
- Integration role: local ABI/header for 8188EE-specific implementation files, especially descriptor construction and chip identification.
- Risks: macros encode hardware-version interpretation very compactly, so misuse can silently classify chips or RF chains incorrectly.
- Study notes: pair this with 8188EE `trx`/`hw` code when following descriptor fields or firmware H2C formats.
