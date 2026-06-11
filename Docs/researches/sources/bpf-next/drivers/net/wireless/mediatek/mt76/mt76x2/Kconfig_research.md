# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/Kconfig

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x2/Kconfig`
Purpose: build-time configuration for mt76x2 common, PCIe, and USB support. Important symbols/configuration: `MT76x2_COMMON`, `MT76x2E`, `MT76x2U`; `MT76x2U` selects `MT76x02_USB`, while both drivers depend on `MAC80211` and their respective bus. Dependencies/integration: controls which objects from the Makefile are compiled and linked. Risks/study notes: feature selection expresses the architectural split clearly: x2 common library plus bus-specific frontends.
