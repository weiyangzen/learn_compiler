# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/rf.h

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/rf.h`
- Purpose: public RF6052 interface for the RTL8723BE subdriver.
- Important symbols/config: `RF6052_MAX_TX_PWR` and prototypes for bandwidth, CCK/OFDM TX-power, and RF configuration entry points.
- Dependencies/integration: included by PHY/HW code that needs to drive RF programming; the implementation lives in `rf.c`.
- Risks/study notes: minimal surface, but it defines the cap used by per-byte TX-power clipping, so any change affects regulatory and thermal behavior across CCK and OFDM paths.
