# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/base.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/base.c`
- Purpose: generic GSP subdevice lifecycle, firmware selection, and RM object setup.
- Important symbols: `nvkm_gsp_intr_nonstall()`/`stall()` search `gsp->intr[]`; init/fini/oneinit forward to backend hooks; `nvkm_gsp_dtor_fws()` releases loaded firmware pieces; `nvkm_gsp_load_fw()` loads `gsp/<name>-<ver>` blobs; `nvkm_gsp_new_()` allocates the subdev, selects a firmware interface, optionally allocates an RM descriptor, and constructs the GSP falcon at `0x110000`.
- Dependencies/integration: depends on firmware loader helpers, Falcon helpers, and backend `nvkm_gsp_fwif` tables.
- Risks/study notes: backend hook presence is optional, so unsupported operations often fail at runtime; constructor has several partial-allocation stages.
