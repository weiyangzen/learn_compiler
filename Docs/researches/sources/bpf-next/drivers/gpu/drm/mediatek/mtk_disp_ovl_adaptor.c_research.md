# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_ovl_adaptor.c

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_ovl_adaptor.c`
- Purpose: pseudo-device that composes ETHDR, MDP RDMA, MERGE, and PADDING sub-blocks into a single “OVL adaptor” abstraction for VDO1-style pipelines.
- Important symbols/config: `comp_matches[]` maps adaptor-local IDs to DDP component IDs and callback tables; `mtk_ovl_adaptor_layer_config()` splits layers wider than `1920` into dual-pipe left/right RDMA paths and feeds them through merge plus ETHDR.
- Dependencies/integration: tightly coupled to `mtk_merge_*`, `mtk_mdp_rdma_*`, `mtk_ethdr_*`, `mtk_mmsys_*`, DRM component framework, and the master DRM driver which spawns this pseudo-platform-device when `DDP_COMPONENT_DRM_OVL_ADAPTOR` appears in a built path.
- Risks: clock-enable unwind is buggy in visible code: on failure it calls `clk_disable` on the stale `comp` variable instead of each earlier component; component discovery walks `dev->parent->parent->of_node->parent`, which is topology-sensitive and fragile; connect/disconnect routes are hard-coded and only cover the expected adaptor graph.
- Study notes: this file is orchestration glue, not a hardware block driver; power/clock/mode-valid/vblank are proxied to whichever child component actually owns that responsibility.
