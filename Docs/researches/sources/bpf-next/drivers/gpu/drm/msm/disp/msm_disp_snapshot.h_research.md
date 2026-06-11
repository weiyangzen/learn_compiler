# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/msm_disp_snapshot.h

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/msm_disp_snapshot.h`
- Purpose: snapshot-state type definitions, constants, and API declarations.
- Important symbols: `MSM_DISP_SNAPSHOT_MAX_BLKS`, `REG_DUMP_ALIGN`, `struct msm_disp_state`, `struct msm_disp_state_block`, plus capture/print/free/add-block function prototypes.
- Dependencies: broad DRM and kernel utility headers, `msm_kms.h`, devcoredump, kthread, PM.
- Integration role: shared header for snapshot producer code and per-subsystem snapshot implementations.
- Risks: header is heavyweight and exposes many internal dependencies; block count limit constant exists but is not enforced in the visible code.
- Study notes: `atomic_state` snapshot is part of the coredump object, not just raw register blocks.
