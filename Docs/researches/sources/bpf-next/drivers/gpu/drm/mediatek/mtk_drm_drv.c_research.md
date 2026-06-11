# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_drm_drv.c

Source group: `group-001705-61e3fcd95945`
Grouped report: `Docs/researches/groups/group-001705-61e3fcd95945_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_drm_drv.c`
- Purpose: top-level MediaTek DRM master driver that discovers DDP components, builds display pipelines, binds subdrivers through the component framework, creates CRTCs, and registers the DRM device.
- Important symbols/config: per-SoC `mtk_mmsys_driver_data` instances define hard-coded or graph-built `main_path`/`ext_path`/`third_path`, connector routes, and min/max geometry constraints; `mtk_drm_of_ddp_path_build_*()` can replace hard-coded paths with devicetree graph-derived ones.
- Dependencies/integration: central glue for all visible subdrivers (`gamma`, `merge`, `ovl`, `rdma`, `dpi`, `dsi`, `ethdr`, `mdp-rdma`, `padding`), DRM GEM DMA/fbdev helpers, runtime PM, display mutex lookup, and the synthetic OVL adaptor platform device.
- Risks: multi-MMSYS coordination is complex and stateful; pipeline discovery depends on correct graph topology and final-output validation; the driver assumes only some block types self-register as components while others are initialized inline through `mtk_ddp_comp_init()`.
- Study notes: `mtk_drm_probe()` handles discovery and component matching, `mtk_drm_bind()` turns multiple MMSYS instances into one DRM device, and `mtk_drm_kms_init()` is where real DRM objects and CRTCs are created.
