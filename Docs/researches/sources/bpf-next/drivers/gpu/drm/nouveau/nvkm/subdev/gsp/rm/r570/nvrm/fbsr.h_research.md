# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/fbsr.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/fbsr.h`
- Purpose: tiny ABI header for internal framebuffer suspend/resume init.
- Important symbols/config: `NV2080_CTRL_CMD_INTERNAL_FBSR_INIT` and `NV2080_CTRL_INTERNAL_FBSR_INIT_PARAMS`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: lets kernel-side RM code pass client/system-memory handles and suspend-resume metadata address to firmware.
- Risks: small ABI surface but fully layout-sensitive because it crosses CPU/GSP boundary.
- Study notes: `bEnteringGcoffState` signals this is tied to GPU power-state transitions, not generic save/restore.
