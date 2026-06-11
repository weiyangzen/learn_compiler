# Research: sources/bpf-next/drivers/gpu/drm/mediatek/mtk_crtc.c

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_crtc.c`
Main MediaTek CRTC implementation: atomic state objects, DDP path power/clock/connect/start/stop, plane-to-component routing, vblank/page-flip completion, optional CMDQ-based deferred register programming, and connector-route output switching. Key study points are `struct mtk_crtc`, `mtk_crtc_ddp_hw_init()/fini()`, `mtk_crtc_update_config()`, and the atomic hooks; visible risks include complex lock/CMDQ concurrency, a suspicious `mtk_crtc_reset()` free path around `crtc->state`, and what looks like double removal of components/mutex membership in `mtk_crtc_ddp_hw_fini()`.
