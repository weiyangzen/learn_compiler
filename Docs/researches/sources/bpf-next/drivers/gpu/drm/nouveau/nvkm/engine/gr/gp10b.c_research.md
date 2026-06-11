# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/gp10b.c

Source group: `group-001743-b75fe6a57501`
Grouped report: `Docs/researches/groups/group-001743-b75fe6a57501_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/gp10b.c`
Purpose: Tegra Pascal variant combining GP100-class GR behavior with GM20B-style ACR descriptor formats. Important symbols: local `gp10b_gr_gpccs_acr`, `gp10b_gr` topology/function table, and `gp10b_gr_fwif[]` using `gm20b_gr_fecs_acr` plus the local GPCCS ACR descriptor. Integration/risk/study notes: it is a composition file with almost no new runtime code, so the main thing to study is which secure-boot ABI each falcon uses.
