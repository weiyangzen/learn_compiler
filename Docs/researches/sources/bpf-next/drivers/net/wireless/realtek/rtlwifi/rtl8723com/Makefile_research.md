# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/Makefile

Source group: `group-002875-bf5a8cbc4e45`
Grouped report: `Docs/researches/groups/group-002875-bf5a8cbc4e45_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723com/Makefile`
- Purpose: build recipe for the shared `rtl8723-common` helper module.
- Important symbols/config: `rtl8723-common-objs := main.o dm_common.o fw_common.o phy_common.o` and `obj-$(CONFIG_RTL8723_COMMON) += rtl8723-common.o`.
- Dependencies/integration: packages the shared firmware, PHY, and DM helpers consumed by both RTL8723AE and RTL8723BE code.
- Risks/study notes: small but important linkage boundary; moving functions between chip-local and common code changes symbol-export expectations.
