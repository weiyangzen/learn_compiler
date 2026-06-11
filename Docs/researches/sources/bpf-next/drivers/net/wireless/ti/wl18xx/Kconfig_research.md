# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/Kconfig

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/Kconfig`
Declares `CONFIG_WL18XX` as a tristate MAC80211-dependent lower driver that selects `WLCORE`. Its role is purely build integration: enabling the wl18xx family module when the wlcore common layer is present. Study note: no bus dependency is declared here because bus support lives under wlcore SPI/SDIO options.
