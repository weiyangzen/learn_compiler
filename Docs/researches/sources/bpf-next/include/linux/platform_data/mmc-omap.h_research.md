# Research: sources/bpf-next/include/linux/platform_data/mmc-omap.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mmc-omap.h`
Purpose: comprehensive OMAP MMC platform-data definition for up to two slots per controller. Key symbols: `OMAP_MMC_MAX_SLOTS`, `struct omap_mmc_platform_data`, nested `slot_data` with many capability/quirk bits, GPIOs, regulator callbacks, card-detect, cover-state, and `omap_mmc_notify_cover_event()`. Integration role is legacy non-DT description of controller+slot wiring, PM behavior, and board-specific power sequencing. Risks/study: this is dense and historically layered; many booleans affect suspend/poweroff semantics, so slot-level fields must be read carefully.
