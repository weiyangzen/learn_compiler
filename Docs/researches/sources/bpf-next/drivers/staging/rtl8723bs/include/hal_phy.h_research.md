# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/hal_phy.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_phy.h`
- Purpose/role: common PHY/RF taxonomy header. Defines antenna-detection feature bits, RF type IDs, `enum rf_path`, wireless mode flags, and `struct SwChnlCmd`/`enum SwChnlCmdID` used to model channel-switch sequences.
- Risks/study: this is mostly shared vocabulary, but many values are consumed indirectly by register programming code. End comment says `__HAL_COMMON_H__` instead of the actual guard name, suggesting low-maintenance legacy code; verify actual users before pruning enums.
