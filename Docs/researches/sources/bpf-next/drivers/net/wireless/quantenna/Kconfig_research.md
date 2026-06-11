# Research: sources/bpf-next/drivers/net/wireless/quantenna/Kconfig

Source group: `group-002847-d808875440a5`
Grouped report: `Docs/researches/groups/group-002847-d808875440a5_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/Kconfig`
- Purpose: top-level vendor menu for Quantenna wireless drivers.
- Important symbols/config: `config WLAN_VENDOR_QUANTENNA`, default `y`, conditional source inclusion of `qtnfmac/Kconfig`.
- Dependencies/integration: only gates submenu visibility.
- Risks/study notes: no behavioral logic.
