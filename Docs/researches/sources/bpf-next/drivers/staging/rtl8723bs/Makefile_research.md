# Research: sources/bpf-next/drivers/staging/rtl8723bs/Makefile

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/Makefile`
- Purpose: build manifest for the large `r8723bs` module.
- Key config: `r8723bs-y` aggregates core, HAL, and OS-dependent translation units; `ccflags-y` adds `include` and `hal` include paths.
- Integration: indicates a layered but non-modular internal architecture: core MAC/MLME, HAL/ODM/firmware glue, and cfg80211/SDIO Linux adaptation.
- Study notes: the provided subset only includes `core/rtw_ap.c` and `core/rtw_btcoex.c`, but the Makefile shows their broader context.
