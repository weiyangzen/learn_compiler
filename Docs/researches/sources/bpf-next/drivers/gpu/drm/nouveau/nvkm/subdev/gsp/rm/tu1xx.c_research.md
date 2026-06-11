# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/tu1xx.c

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/tu1xx.c`
- Purpose: describes RM-facing class IDs for Turing-family GPU engines and display channels.
- Important symbols/config: `const struct nvkm_rm_gpu tu1xx_gpu` with display channel classes, usermode class, FIFO channel class/doorbell helper, and GR/CE/NVDEC/NVENC class IDs.
- Dependencies: `gpu.h`, FIFO private helpers, and `nvif/class.h` hardware class constants.
- Integration role: attached from `tu102_gsp`/`tu116_gsp` as `.rm.gpu`, giving RM code chip-specific class numbers without per-chip logic.
- Risks: pure constant table, but class mismatches would break object allocation or channel creation across the GSP RM boundary.
- Study notes: no OFA/NVJPG entry here, so those paths likely use generic engine allocation without a class constant in this table.
