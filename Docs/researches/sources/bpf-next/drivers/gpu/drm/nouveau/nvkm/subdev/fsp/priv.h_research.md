# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/priv.h

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fsp/priv.h`
- Purpose: private FSP ABI between chipset files and the shared constructor.
- Important symbols: `struct nvkm_fsp_func` with `wait_secure_boot` and nested `cot` metadata including `version`, size fields, and `boot_gsp_fmc`; declarations for `nvkm_fsp_new_()` and GH100 helpers.
- Dependencies/integration: included by all FSP implementation files.
- Risks/study notes: firmware compatibility is encoded here as raw lengths and callback presence.
