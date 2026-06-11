# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_m2m.c

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_m2m.c`
- Purpose: V4L2 mem2mem frontend for the legacy MDP driver, including formats, buffer queues, selection/crop/scale validation, controls, context lifecycle, and worker scheduling.
- Important symbols: format table `mtk_mdp_formats[]`; `mtk_mdp_try_fmt_mplane()` and `mtk_mdp_try_crop()` for bounds/alignment enforcement; worker `mtk_mdp_m2m_worker()` translates current buffers into VPU/shared-memory state and calls `mtk_mdp_vpu_process()`.
- Dependencies: V4L2 mem2mem/ioctl/control APIs, vb2 DMA-contig, PM runtime, register-population helpers from `mtk_mdp_regs.h`, and VPU helpers.
- Integration role: user-facing `/dev/video*` interface for format negotiation, crop/compose, controls, buffer management, and job dispatch.
- Risks: default payload initialization is simplistic; release path deinitializes per-context VPU state but does not visibly unregister global VPU support when last context closes; scaling ratio checks use integer division and may under-detect borderline ratios.
- Study notes: single-plane `V4L2_PIX_FMT_YVU420` is expanded into derived U/V addresses manually in `mtk_mdp_prepare_addr()`, which is an important format-specific quirk.
