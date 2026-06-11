# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_manager.c

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_manager.c`
- Purpose: global coordinator for single-DSI and bonded dual-DSI topologies, including bridge integration, shared PHY/host sequencing, synchronized command transfers, and topology discovery from DT.
- Important symbols/configuration: `msm_dsi_manager` singleton tracks up to two DSIs, bonded/sync mode, and which link is master; helper macros like `IS_BONDED_DSI()` and `IS_MASTER_DSI_LINK()` drive most branching; `dsi_mgr_bridge_*` functions implement the DRM bridge for DSI outputs.
- Dependencies/integration: consumes host and PHY APIs from `dsi_host.c`/`dsi.h`, creates a bridge connector, and attaches downstream panel/bridge via `msm_dsi->next_bridge`. Command transfers fan out through `msm_dsi_manager_cmd_xfer()` and `_trigger()`.
- Risks: global singleton state means registration order and teardown must stay consistent. Bonded DSI has asymmetric rules: only master creates/controls the external bridge path, but both hosts/PHYs may need power, mode, IRQ, and command sequencing. Sync mode suppresses some transfers on `DSI_0`, so debugging requires knowing the topology.
- Study notes: this file explains how one DRM encoder can drive one or two DSI controllers. Trace `msm_dsi_manager_register()` and bridge `pre_enable/post_disable` for the topology-dependent lifecycle.
