# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/Makefile

Source group: `group-002853-4be353ae93d4`
Grouped report: `Docs/researches/groups/group-002853-4be353ae93d4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/Makefile`
- Purpose: subdirectory build router for `rtl8180/` and `rtl8187/`.
- Important symbols/config: `obj-$(CONFIG_RTL8180) += rtl8180/`, `obj-$(CONFIG_RTL8187) += rtl8187/`.
- Dependencies/integration: connects `rtl818x` Kconfig choices to concrete driver subtrees.
- Risks/study notes: none beyond build wiring.
