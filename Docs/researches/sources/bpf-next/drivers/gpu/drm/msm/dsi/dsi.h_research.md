# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi.h

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi.h`
- Purpose: public DSI subsystem interface shared across host, manager, PHY, and callers.
- Important symbols/configuration: `struct msm_dsi` carries device/host/PHY/bridge identity; constants `DSI_0`, `DSI_1`, `DSI_MAX`; large API surface for manager registration, command transfer, host power/transfer/modeset helpers, PHY control, and snapshot/test-pattern support.
- Dependencies/integration: includes DRM bridge/CRTC/MIPI DSI types and snapshot support; serves as the internal ABI for the DSI stack in this driver tree.
- Risks: many subsystems depend on these prototypes and semantic contracts, especially paired prepare/restore transfer APIs and power-on/off sequencing.
- Study notes: use this header to understand layering: manager coordinates multi-host topology, host handles controller registers/packets, PHY handles clocks/electrical setup.
