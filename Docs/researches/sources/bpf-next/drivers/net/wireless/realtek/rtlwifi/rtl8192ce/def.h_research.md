# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/def.h

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/def.h`
- Purpose: chip-family definitions for version IDs, RF/power-state enums, queue selectors, and small support structs.
- Important symbols: `enum version_8192c` encodes silicon/vendor/cut variants; `enum rf_optype`, `enum rf_power_state`, and `enum rtl_desc_qsel` are used across PHY/HW code; macros like `CHIP_BONDING_IDENTIFIER`, `RF_TYPE_1T2R`, `CHIP_VER_B` feed chip-version decoding.
- Dependencies: generic kernel `BIT()` and driver-wide types/macros from included headers.
- Integration role: provides the semantic enums/macros used by init, version detection, power management, queue selection, and RF mode selection.
- Risks: version naming has typos (`VERSION_NORMA_UMC...`), and “enum rf_power_state” names (`RF_ON`, etc.) differ from later runtime state names (`ERFON`, `ERFOFF`) used elsewhere, increasing cognitive overhead.
- Study notes: read alongside `_rtl92ce_read_chip_version()` in `hw.c` to see how raw register bits map to RF topology and cut-specific behavior.
