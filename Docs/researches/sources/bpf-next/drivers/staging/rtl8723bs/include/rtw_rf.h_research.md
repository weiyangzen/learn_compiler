# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_rf.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_rf.h`
- Purpose/role: RF/common PHY constants: PHY type IDs, rate count, slot-time values, channel-plan sizing, regulatory-class layout, capability bits, and channel-width/offset enums.
- Risks/study: mostly shared constants, but values like `MAX_CHANNEL_NUM` and `enum channel_width` underpin scan/channel code across the stack. Keep aligned with the 2.4 GHz-only assumptions visible here.
