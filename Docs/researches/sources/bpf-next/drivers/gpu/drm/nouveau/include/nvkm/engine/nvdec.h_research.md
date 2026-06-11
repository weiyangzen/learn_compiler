# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/nvdec.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/engine/nvdec.h`
NVDEC engine object combines generic engine and embedded Falcon. `struct nvkm_nvdec` is minimal, so most behavior likely comes from Falcon/common engine ops; constructors are exported for `gm107`, `tu102`, `ga102`. Integration role is decode-engine registration and firmware control.
