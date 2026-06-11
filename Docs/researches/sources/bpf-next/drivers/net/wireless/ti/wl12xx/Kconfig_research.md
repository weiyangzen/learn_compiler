# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/Kconfig

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/Kconfig`
- Purpose: build-time configuration entry for the newer wl12xx driver family.
- Important symbols/config: `config WL12XX` depends on `MAC80211`, selects `WLCORE`, and explicitly excludes wl1251 support.
- Dependencies/integration: drives whether `drivers/net/wireless/ti/wl12xx/Makefile` objects are built.
- Risks/study notes: the help text matters architecturally: wl1251 remains a separate driver, while wl12xx is layered atop wlcore.
