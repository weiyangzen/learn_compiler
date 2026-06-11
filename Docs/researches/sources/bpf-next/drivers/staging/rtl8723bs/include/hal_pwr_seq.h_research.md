# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_pwr_seq.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_pwr_seq.h`
- Purpose/role: declarative 8723B power-transition script definitions. It includes `HalPwrSeqCmd.h`, enumerates state-transition lengths, and defines macro-expanded step tables such as `RTL8723B_TRANS_CARDEMU_TO_ACT`, `..._ACT_TO_LPS`, `..._SWLPS_TO_ACT`, with matching `extern struct wlan_pwr_cfg ..._flow[]` arrays.
- Risks/study: these macros encode register writes/polls/delays with interface masks, so ordering and step counts are part of the runtime contract. Any edit must keep the `_STEPS` counts synchronized with the emitted arrays and preserve USB/SDIO/PCI conditional behavior.
