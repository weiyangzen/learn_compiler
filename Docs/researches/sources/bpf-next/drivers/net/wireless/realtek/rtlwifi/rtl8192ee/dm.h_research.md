# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/dm.h

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/dm.h`
- Purpose: constant/configuration header for RTL8192EE dynamic management.
- Important symbols/config: threshold values (`OFDMCCA_TH`, `DM_DIG_FA_TH*`, `CFO_THRESHOLD_*`), state enums encoded as macros (`MF_*`, `DM_RATR_STA_*`, ATC status), and a large register map grouped by RF/BB/MAC pages.
- Dependencies: consumed throughout `dm.c` and likely other RTL8192EE modules.
- Integration role: centralizes the hardware register addresses and heuristic tunables that drive DM behavior.
- Risks: dense macro namespace and many hard-coded thresholds mean changes have broad behavioral effects. Register naming is accurate but verbose; misuse is easy because many addresses are near each other and page-based.
- Study notes: use this file as the lookup table when reading `dm.c`; nearly every “why this register?” question resolves here.
