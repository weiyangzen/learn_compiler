# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_phy_reg.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_phy_reg.h`
- Purpose/role: tiny register-mask header defining `bRFRegOffsetMask` for RF register accesses.
- Risks/study: single constant, but it directly constrains addressable RF register bits; changing it would alter low-level register encoding behavior. Treat as hardware ABI, not a style cleanup target.
