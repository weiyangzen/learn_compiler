# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-m2m.c

Source group: `group-002188-ae7ffc88d040`
Grouped report: `Docs/researches/groups/group-002188-ae7ffc88d040_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/mtk-mdp3-m2m.c`
- Purpose: V4L2 mem2mem userspace interface for MDP3 image processing, including queue setup, format/selection control, job submission, and per-file-handle lifecycle.
- Important symbols: `mdp_m2m_device_run()` builds `img_ipi_frameparam`, asks the VPU for config, then submits CMDQ; `mdp_m2m_start_streaming()` validates scaling and initializes VPU once per context; ioctl handlers wrap format negotiation, crop/compose, and standard controls (`HFLIP`, `VFLIP`, `ROTATE`).
- Dependencies/integration: depends on helpers from `mtk-mdp3-regs.c` (`mdp_try_fmt_mplane`, crop/scale checks, src/dst config builders), VPU entrypoints, and V4L2 M2M/VB2 DMA-contig; completion of async hardware work comes back through `mdp_m2m_job_finish()`.
- Risks/study notes: pipeline is effectively single-job serialized through `job_count` waiting, even if hardware may support more; crop state is stored on the capture-side `mdp_frame`, which is non-obvious; open path seeds default formats using `def_limit` minima.
