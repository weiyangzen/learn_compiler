# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/def.h

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/def.h`
- Purpose: RTL8192EE local definitions for descriptor rates, queue selectors, RX descriptor count, and chip versions.
- Important symbols/config: `enum version_8192e`, `enum rtl_desc_qsel`, and `enum rtl_desc92c_rate`; helper macros `IS_HT_RATE`, `IS_CCK_RATE`, `IS_OFDM_RATE`; channel-offset constants.
- Dependencies: shared by multiple RTL8192EE source files.
- Integration role: common semantic constants for TX/RX/DM/FW code.
- Risks: rate enum is named `92c` even in a `92e` file, which signals reuse across chips and can hide subtle hardware mismatches if assumptions diverge.
- Study notes: this is the minimum glossary for interpreting TX rates and queue IDs in the RTL8192EE sources.
