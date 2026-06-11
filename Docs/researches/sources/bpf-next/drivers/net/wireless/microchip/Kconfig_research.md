# Research: sources/bpf-next/drivers/net/wireless/microchip/Kconfig

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/microchip/Kconfig`
- Purpose: top-level vendor menu gate for Microchip wireless drivers.
- Important symbols/configuration: `config WLAN_VENDOR_MICROCHIP`, default `y`, and subordinate include of `wilc1000/Kconfig`.
- Integration role: purely build-time visibility control in Kconfig hierarchy.
- Risks/study notes: saying `N` only hides prompts, per the help text; it does not alter code outside Kconfig selection.
