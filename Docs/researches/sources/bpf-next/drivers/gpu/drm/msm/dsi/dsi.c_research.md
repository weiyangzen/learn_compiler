# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi.c

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi.c`
- Purpose: top-level MSM DSI platform driver wrapper around host/PHY/manager subsystems.
- Important symbols/configuration: helper accessors expose command/video mode, DSC config, and wide-bus status; `dsi_init()` allocates `struct msm_dsi`, initializes the host, finds the PHY, and registers with the DSI manager; bind/unbind integrate with MSM KMS and optionally attach an external bridge.
- Dependencies/integration: relies on `msm_dsi_host_*`, `msm_dsi_manager_*`, PHY driver registration, runtime PM ops, and DRM component framework. `msm_dsi_modeset_init()` delegates connector/bridge creation to the manager.
- Risks: probe intentionally suppresses `-ENODEV` to tolerate unconnected ports; destroy paths must handle partially initialized objects. Bonded/slave DSI intentionally skips connector creation, so lifecycle differs by topology.
- Study notes: this file is the orchestration shell; most real behavior lives in `dsi_host.c` and `dsi_manager.c`.
