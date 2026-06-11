# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/mxms.h

Source group: `group-001753-010efa133f85`
Grouped report: `Docs/researches/groups/group-001753-010efa133f85_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/mxms.h`
- Purpose: public internal header for MXMS parsing.
- Important symbols: `struct mxms_odev`, parser/validation prototypes, `mxms_foreach()` callback signature.
- Dependencies: `priv.h` for `struct nvkm_mxm`.
- Integration role: shared contract between parser core and MXM consumers.
- Risks: minimal abstraction; callers must know MXMS blob lifetime is owned by `struct nvkm_mxm`.
