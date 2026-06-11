# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cdm.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cdm.c`
Implements low-level CDM register programming for chroma downsampling plus CSC and optional HDMI packer setup, with generation-gated pingpong binding. Core paths are `dpu_hw_cdm_setup_cdwn()`, `dpu_hw_cdm_enable()`, and `dpu_hw_cdm_bind_pingpong_blk()`; risks are strict YUV-only enable, unsupported `CHROMA_H1V2` for HDMI output, and many bitfield/register writes whose validity depends on correct `dpu_hw_cdm_cfg` population.
