# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/Kconfig

Source group: `group-002853-4be353ae93d4`
Grouped report: `Docs/researches/groups/group-002853-4be353ae93d4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/Kconfig`
- Purpose: Kconfig for legacy `rtl818x` family drivers.
- Important symbols/config: `RTL8180` (PCI), `RTL8187` (USB), both depending on `MAC80211`; `EEPROM_93CX6` selected; hidden `RTL8187_LEDS` auto-enables LED support when possible.
- Dependencies/integration: drives compilation of `rtl818x/rtl8180` and `rtl818x/rtl8187`.
- Risks/study notes: help text documents device coverage and clarifies that Linksys `WUSB54GC-EU v2` belongs here while other revisions do not.
