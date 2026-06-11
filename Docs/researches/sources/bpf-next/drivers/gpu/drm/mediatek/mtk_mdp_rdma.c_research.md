# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_mdp_rdma.c

Source group: `group-001706-77d24c7fa759`
Grouped report: `Docs/researches/groups/group-001706-77d24c7fa759_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_mdp_rdma.c`
Purpose: MediaTek MDP RDMA block driver/configurator for feeding image data into a display pipeline with optional YUV-to-RGB CSC. Important symbols: format conversion helpers, FIFO/GMCIF tuning in `mtk_mdp_rdma_fifo_config()`, lifecycle hooks `start/stop/power/clk`, and programming routine `mtk_mdp_rdma_config()`. Dependencies: DRM format metadata, CMDQ/DDP register writers, runtime PM, and clock framework. Integration role: componentized display sub-block whose config is driven externally via `struct mtk_mdp_rdma_cfg`; exports supported formats list for plane/pipeline setup. Risks/study notes: only a limited format table is exposed even though `rdma_fmt_convert()` recognizes more 10-bit formats; CSC matrix selection only distinguishes BT709 vs BT601; compressed-path bits are always cleared, so AFBC/UFBDC are not actually enabled here.
