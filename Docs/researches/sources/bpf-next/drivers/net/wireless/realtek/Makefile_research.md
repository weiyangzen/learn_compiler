# Research: sources/bpf-next/drivers/net/wireless/realtek/Makefile

Source group: `group-002853-4be353ae93d4`
Grouped report: `Docs/researches/groups/group-002853-4be353ae93d4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/Makefile`
- Purpose: top-level build dispatch for Realtek wireless drivers.
- Important symbols/config: `obj-$(CONFIG_RTL8180)`, `CONFIG_RTL8187`, `CONFIG_RTLWIFI`, `CONFIG_RTL8XXXU`, `CONFIG_RTW88`, `CONFIG_RTW89`.
- Dependencies/integration: ties Kconfig symbols to subdirectories.
- Risks/study notes: straightforward; use it to locate which subtree owns a given config symbol.
