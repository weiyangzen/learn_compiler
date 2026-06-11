# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/pwrseq.h

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/pwrseq.h`
- Purpose: declarative power-sequence script header for RTL8723BE/8723B state transitions. It defines step counts plus macro-expanded `struct wlan_pwr_cfg` command lists for `CARDEMU`, `ACT`, `LPS`, `SUS`, `PDN`, and card-disable flows.
- Important symbols/config: `RTL8723B_TRANS_*_STEPS`, command macros like `RTL8723B_TRANS_CARDEMU_TO_ACT`, and exported flow arrays such as `rtl8723B_power_on_flow`, `rtl8723B_suspend_flow`, `rtl8723B_enter_lps_flow`. Commands use `PWR_CMD_WRITE`, `PWR_CMD_POLLING`, `PWR_CMD_DELAY`, interface masks, and base-address selectors from `../pwrseqcmd.h`.
- Dependencies/integration: consumed by power-management code that materializes these macro lists into the extern flow arrays and runs them against MAC/SDIO/PCIe registers. Register offsets here match names later defined in `reg.h`.
- Risks/study notes: this file mixes PCIe, USB, and SDIO conditionals in one script set; mistakes in interface masks are hard to audit. There is also visible naming/shape drift: `CARDEMU_TO_CARDDIS` and `CARDDIS_TO_CARDEMU` macros exist, but extern flow sizes for enable/disable use `*_ACT_TO_CARDEMU` and `*_CARDEMU_TO_PDN` counts, so the eventual array composition should be checked in the implementation file.
