# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/priv.h

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/priv.h`
- Purpose: private GSP ABI and helper declarations.
- Important symbols: `struct nvkm_gsp_fwif`, firmware declaration macros, `struct nvkm_gsp_func`, externs for chipset-specific falcon/fwsec helpers, and inline wrappers for optional `fwsec_sb` hooks.
- Dependencies/integration: central contract for all GSP backend files and the RM subtree.
- Risks/study notes: large optional surface area means capability mismatches are easy unless each backend fills the right hooks.
