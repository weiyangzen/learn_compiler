# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/base.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/volt/base.c`
- Purpose: generic voltage mapping, VID table parsing, BIOS CVB/VMAP interpretation, and subdev lifecycle.
- Important symbols/deps: `nvkm_volt_get/set`, `nvkm_volt_map_min/map`, `nvkm_volt_set_id`, `nvkm_volt_parse_bios()`, `nvkm_volt_ctor/new_()`.
- Integration/risk/study notes: this is the policy core for translating BIOS IDs or speedo/temp models into microvolts. Risks are concentrated in BIOS parsing assumptions and in choosing the “best” supported VID not below requested voltage.
