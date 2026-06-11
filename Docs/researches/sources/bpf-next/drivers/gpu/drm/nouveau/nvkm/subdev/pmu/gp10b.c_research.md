# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gp10b.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/pmu/gp10b.c`
- Purpose: GP10B extends the GM20B secure PMU path with multi-falcon bootstrap support.
- Important symbols/deps: `gp10b_pmu_acr_bootstrap_multiple_falcons()`, `gp10b_pmu_acr`; reuses `gm20b_pmu`, `gm20b_pmu_load()`, and ACR build helpers from GM20B.
- Integration/risk/study notes: firmware flow is still GM20B-style, but ACR can now bootstrap FECS/GPCCS together. `wpr_lo/hi` are hard-coded `0 /*XXX*/`, signalling incomplete or externally-fixed WPR addressing assumptions.
