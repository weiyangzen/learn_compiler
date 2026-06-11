# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gm20b.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/gm20b.c`
- Purpose: GM20B Tegra voltage backend choosing between two CVB tables and per-speedo minimum voltages.
- Important symbols/deps: `gm20b_cvb_coef[]`, `gm20b_na_cvb_coef[]`, `speedo_to_vmin[]`, `gm20b_volt_new()`.
- Integration/risk/study notes: constructor selects coefficient family from `gpu_speedo_id`; invalid IDs fail early. Voltage policy is entirely data-driven here.
