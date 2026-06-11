# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_cfg.h

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_cfg.h`
- Purpose: DSI configuration/ops type definitions and hardware-version constants.
- Important symbols/configuration: enumerates supported major/minor revisions, `DSI_6G_REG_SHIFT`, `VARIANTS_MAX`, and structs `msm_dsi_config`, `msm_dsi_host_cfg_ops`, `msm_dsi_cfg_handler`.
- Dependencies/integration: shared between the static config database and the DSI host implementation.
- Risks: revision constants are part of version dispatch; incorrect values break config selection even if runtime version probing succeeds.
- Study notes: the presence of both `cfg` and `ops` in one handler is key: one chooses board resources, the other chooses controller behavior.
